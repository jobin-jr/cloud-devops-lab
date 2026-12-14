# Operational Runbook: Multi-Cloud Bunny EdgeScript GeoDNS Steering (TCP BBR) & Java 25 ZGC Latency Spike Triage

**Runbook Identifier:** `RB-EDGE-BBR-ZGC01`  
**Target Architecture:** Bunny DNS + EdgeScripting (`Type 11`), Multi-Cloud Linux HAProxy/BBR Edge Nodes, Containerized Java 25 (Generational ZGC) Game Origin  
**Traffic Baseline:** ~25–40 Concurrent Real-Time TCP Sessions (~20,000+ Daily Authoritative DNS Queries Across 3 Cloud PoPs)  
**Severity Level:** 🟠 P2 (Suboptimal Regional Routing / Periodic Client Ping Spikes at 20.0 TPS)  
**Target Recovery Time Objective (RTO):** < 5 Minutes (Routing Override) / Next Scheduled Off-Peak Window (JVM Flags)  

---

## 1. Incident Overview & Production Context

Real-time multiplayer game traffic (`Minecraft 1.21.x` over persistent TCP `:25565`) exposes two failure modes that standard ICMP health checks and server tick (`TPS`) monitors routinely miss:

1. **Suboptimal GeoIP / Carrier Hairpinning (Edge Routing Layer):** Static country-level GeoDNS fails when mobile carrier CGNAT gateways (`AS55836`, `AS45609`, `AS38266`) shift regional egress across state borders, or when APAC ISPs hairpin via US-West (`210–300 ms`) to reach one Mumbai cloud PoP while peering via Singapore (`55–97 ms`) to reach another PoP in the same region.
2. **Periodic Simultaneous `playerPing` Spikes (`564–961 ms`) at `20.0 TPS` (Origin Container Layer):** Players connected through separate cloud providers report simultaneous latency spikes every `~3.5 minutes`, even while server tick rate stays pinned at `20.0 TPS` and edge-to-origin wire probes record `0%` packet loss.

```mermaid
graph LR
    Client["Player Client / Resolver<br>(EDNS Client Subnet /24)"] -->|SRV + A Query| Bunny["Bunny Authoritative DNS<br>+ EdgeScript (TTL 30s)"]
    Bunny -->|ASN + Lat/Lon Cell Match| PoP_A["PoP A: OCI Mumbai<br>(198.51.100.10:25565)"]
    Bunny -->|ASN + Lat/Lon Cell Match| PoP_B["PoP B: GCP Mumbai<br>(203.0.113.20:25565)"]
    Bunny -->|ASN + Lat/Lon Cell Match| PoP_C["PoP C: Azure Central IN<br>(192.0.2.30:25565)"]

    PoP_A -->|TCP BBR + PROXYv2| Origin["Isolated Java 25 Origin<br>(Generational ZGC • 3 vCPU Container)"]
    PoP_B -->|TCP BBR + PROXYv2| Origin
    PoP_C -->|TCP BBR + PROXYv2| Origin

    PoP_A -.->|ss -tin BBR minrtt| Brain["Python Route & Quorum Brain<br>(153 Unit Tests • Bunny API)"]
    PoP_B -.->|ss -tin BBR minrtt| Brain
    PoP_C -.->|ss -tin BBR minrtt| Brain
    Brain -->|Atomic Script Upload + Release| Bunny
```

---

## 2. Scenario A: Closed-Loop Bunny EdgeScript GeoDNS Steering & SLP Probe Poisoning

### Trigger Symptoms
- A connected player on **PoP A (OCI)** has a clean, low-latency session (`38.3 ms` TCP BBR `minrtt`), yet `dig +subnet=<player_/24>` suddenly begins returning **PoP C (Azure)** where the same carrier path measures `110.8 ms` (`+72.5 ms` regression on next reconnect).
- Or, players on a specific regional mobile ISP experience `180–260 ms` hairpin routing because country-level GeoDNS cannot distinguish intra-country carrier cells.

### Step 1: Read-Only DNS & Socket Triage (Zero Player Disruption)

Execute non-destructive checks from the control node before touching any routing table:

```bash
# 1. Compare authoritative Bunny EdgeScript ECS answer vs public recursive resolver (Google 8.8.8.8)
dig +subnet=198.51.100.0/24 gw.example.com A @kiki.bunny.net +noall +answer +opt
dig +subnet=198.51.100.0/24 gw.example.com A @8.8.8.8 +noall +answer

# 2. Inspect live kernel TCP BBR minrtt, srtt, and retransmit counters on each edge PoP
ss -tin state established '( sport = :25565 )' | awk 'NR%2==1 {peer=$5} NR%2==0 {print peer, $0}' | grep -E "bbr:|rtt:"

# 3. Verify Bunny DNS zone & script release history ( strictly HTTP GET — zero writes )
curl -sS -H "AccessKey: ${BUNNY_API_KEY}" \
  "https://api.bunny.net/compute/script/${BUNNY_SCRIPT_ID}/releases" | jq '.Items[:5]'
```

### Root Cause Caught in Production: Unauthenticated Server-List Ping (`NextState=1`) Overwrite
In Minecraft's protocol, server-list browser pings (`NextState=1` MOTD status) open a brief 2-packet TCP handshake without authenticating or entering an active BBR congestion window.

1. An unauthenticated server-list ping arrived from a high-jitter mobile tower inside geo-cell `55836:11:42` measuring `110.8 ms` on PoP C vs `136.0 ms` on PoP A.
2. The route optimizer promoted `"55836:11:42": "pune"` into the EdgeScript `DYN_ASN` map — inadvertently overriding a cell where an **active, authenticated player session** (`>= 12s` duration, `BBR` congestion control) was already sustaining `38.3 ms` on PoP A.

### Surgical Fix & Safeguards Implemented

1. **Active Mature BBR Session Guard:** Modified the Python route optimizer so unauthenticated `ServerList` SYN probes can **never** overwrite or create a `DYN_ASN` geo-cell rule when an active/recent mature (`>= 12s`) clean TCP BBR player socket in that cell proves the existing PoP is faster.
2. **True Wire-Cost Normalization:** Normalized each edge PoP's effective score (`effective_ms = client_bbr_minrtt + pop_to_origin_wire_ms`) using measured PoP-to-origin wire medians (`2.5 ms`, `4.2 ms`, `5.5 ms`) rather than static penalty estimates, preventing `7–10 ms` peering wins from being masked.
3. **External Multi-Witness Failover Quorum (`MonitorType=0`):** Kept Bunny native record `MonitorType=0` and managed active `POOL` IPs via an external quorum controller with witness partition guards. During scheduled `05:00 IST` (`20s`) origin restarts, the controller enters `DEGRADED` suppression cleanly with **0 false DNS flips** and **0 risk of unfiltered all-offline fallback**.
4. **Sanitized EdgeScript Steering Pattern (`Type 11` DNS Script):**

```javascript
// Sanitized Bunny DNS EdgeScript pattern (ECMAScript / DNS Request Handler)
const POOL = {
  oci: "198.51.100.10",
  gcp: "203.0.113.20",
  pune: "192.0.2.30",
  fallback: "198.51.100.10"
};

// Auto-generated by control-plane optimizer (ASN or "ASN:latBucket:lonBucket" -> PoP key)
const DYN_ASN = {
  "45271:11:41": "gcp",   // Verified -153ms peering win over default PoP
  "20326:0:51": "pune"    // Verified -117ms direct route vs US-West hairpin
};

function handleDnsQuery(request) {
  const geo = request.clientGeo || {};
  const asn = String(geo.asn || "");
  const latBucket = Math.floor((Number(geo.latitude) + 90) / 2.5);
  const lonBucket = Math.floor((Number(geo.longitude) + 180) / 2.5);
  const cellKey = `${asn}:${latBucket}:${lonBucket}`;

  const targetKey = DYN_ASN[cellKey] || DYN_ASN[asn] || "fallback";
  const ip = POOL[targetKey] || POOL.fallback;
  return new DNSResponse([new ARecord(request.domain, ip, 30)]);
}
```

5. **Regression Gate:** Validated across **`153` Python `unittest` cases** covering canary promotion, revert hysteresis, mature BBR probe protection, mega-ASN geo-cell splitting, and `15/15` live `dig +subnet=` parity checks between `@kiki.bunny.net` and `@8.8.8.8`.

---

## 3. Scenario B: Simultaneous `playerPing` Spikes (`564–961 ms`) at `20.0 TPS` (Java 25 ZGC in a 3-vCPU Container)

### Trigger Symptoms
- Multiple players routed through **different** cloud shields (`PoP A` and `PoP C`) report spiking at the exact same timestamp (`~15:03 UTC` and `~15:13 UTC`).
- Standard game-server health indicators look completely healthy:
  - Server tick rate: **`20.0 TPS`** (`median MSPT ~11 ms`, `single-tick max 22.86–31.2 ms` — well below the `50.0 ms` tick budget).
  - Edge shield CPU idle: `80.7%–98.5%` idle, `0.0%` CPU steal, `0` HAProxy retries, `0` firewall drops.
  - Continuous PoP-to-origin TCP/RPC probes (`215` consecutive samples): `1.97–5.88 ms` on PoP A, `5.59 ms` median (`11.34 ms` max) on PoP C — **0 network spikes**.

### Diagnostic Decision Tree

```mermaid
graph TD
    A["Players on Multiple Clouds Spike Simultaneously"] --> B["Check Edge-to-Origin Wire Probes & HAProxy Retries"]
    B -->|Wire Spikes / Retries > 0| C["Upstream Transit or Origin NIC Saturation"]
    B -->|0 Wire Spikes & 20.0 TPS| D["Inspect Spark playerPing Timeline + JVM GC Logs (-Xlog:gc*)"]
    D --> E["Check Container Exposed vCPU Count vs JVM Thread Pool"]
    E -->|3 vCPUs Shared by Tick + 4 Netty + ZGC| F["Correlate Major GC Timestamps With playerPing Peaks"]
    F -->|Exact Timestamp Match| G["Netty I/O Thread Starvation During Concurrent Major ZGC"]
```

### Step 1: Forensic Correlation (`spark` + Unified JVM GC Logs)

1. **Check Exposed Container CPU Threads & Memory Ceiling:**
   - Spark platform metadata reported `threads: 3` (`3 vCPU` ceiling on AMD EPYC container) and `12,288 MB` container memory limit.
   - Inside those `3` vCPU threads ran: `1` main game tick thread + `4` Netty Epoll I/O threads + `2` async entity-tracker threads + Generational ZGC threads (`ConcGCThreads=1`).

2. **Correlate JVM ZGC Logs Against `spark` `playerPing` & Process CPU Peaks:**
   - Original startup flags used `-Xms4G -Xmx8G -XX:SoftMaxHeapSize=7G` under a `100–280 MB/s` allocation rate.
   - ZGC hit `83%` heap occupancy (`6,776–6,800 MB`) every `24–40 seconds` (`Minor Collection (High Usage)`) and executed a **`3.59–3.79 second` concurrent `Major Collection (Proactive)`** every `~3m 10s–3m 40s`:

| JVM Unified GC Log Event (`UTC`) | Major GC Duration | Spark `cpuUsageProcess` | Spark `playerPing` Max | Main Tick Loop (`TPS` / Max `MSPT`) |
| :--- | :--- | :--- | :--- | :--- |
| `14:59:46 – 14:59:50Z` (`Major Proactive`) | `3.787 s` | Spiked to **`44.7%`** | **`961 ms`** | `20.0 TPS` (`< 23 ms`) |
| `15:03:28 – 15:03:31Z` (`Major Proactive`) | `3.665 s` | Jumped `6.7% -> 11.7%` | **`143 ms -> 564 ms`** | `20.0 TPS` (`20.84 ms`) |
| `15:13:39 – 15:13:42Z` (`Major Proactive`) | `3.596 s` | Elevated concurrent burst | Simultaneous client report | `20.0 TPS` (`31.20 ms` max) |

> [!NOTE]
> **Explicit Verification Boundary (Chrooted Container Environment):**  
> On managed game containers with chrooted SFTP access where `/sys/fs/cgroup/cpu.stat` (`nr_throttled` / `throttled_usec`) cannot be read directly from the host kernel, CFS quota throttling vs. 3-vCPU run-queue contention on Netty Epoll threads is documented explicitly as an inference from `threads=3` + timestamp-aligned `44.7%` CPU / `564–961 ms` `playerPing` spikes, and verified by post-change GC telemetry.

### Step 2: Off-Peak Surgical Remediation (`12 GB` Container Memory Budget)

During the scheduled `05:00 IST` `0`-player window, widened Generational ZGC heap headroom while preserving ~`3 GB` native off-heap safety margin inside the `12,288 MB` container:

```text
Container Cgroup Memory Limit: 12,288 MB (12.0 GB)
├── JVM Initial/Max Heap (-Xms8G -Xmx9G): 9,216 MB  [Eliminates heap resize stalls]
├── ZGC Soft Ceiling (-XX:SoftMaxHeapSize=8G): 8,192 MB  [+1 GB breathing room above working set]
├── ZGC Thread Bound (-XX:ConcGCThreads=1): 1 Thread [Prevents saturating all 3 container vCPUs]
├── Netty DirectMemory (-XX:MaxDirectMemorySize=512M): 512 MB
└── Metaspace, Thread Stacks, jemalloc & OS Buffers: ~2,560 MB Margin (Zero OOM-Kill Risk)
```

### Step 3: Post-Change Production Verification (`14+` Hours Live)
- **Eliminated `High Usage` Minor GC Stalls:** `Minor Collection (High Usage)` events (which previously fired every `24–40 s` at `83%` heap occupancy) dropped to **`0` events** across `14+` continuous hours.
- **Major ZGC Cycle Duration:** Dropped from **`3.60–3.79 s` down to `0.96–1.47 s` (off-peak/daytime) and `1.87–2.18 s` (evening peak load)** (`~43%–62%` shorter concurrent CPU window).
- **Upstream Stability:** `0` HAProxy `TCPCHK` drops over `14+` continuous hours post-restart; `20.0 TPS` maintained under daytime and evening peak load.

---

## 4. Root Cause Analysis (RCA) — 5-Whys Framework

```text
Problem: Players on separate cloud PoPs experienced periodic 564-961 ms ping spikes every ~3.5 minutes despite 20.0 TPS and 0% edge packet loss.
Why 1: Netty Epoll I/O threads on the origin experienced brief scheduling delays flushing keepalive and entity packets.
Why 2: Generational ZGC ran 3.6-3.8 second concurrent Major Collections every ~3.5 minutes, saturating CPU budget alongside tick and I/O threads.
Why 3: ZGC hit 83% heap occupancy (6.8 GB / 8.0 GB) every 24-40 seconds under a 100-280 MB/s allocation rate.
Why 4: SoftMaxHeapSize=7G on -Xmx8G left insufficient young-generation breathing room inside a 3-vCPU container.
Why 5: Initial heap sizing conservatively targeted an 8 GB ceiling despite the container having a 12,288 MB cgroup budget.

Corrective Action: Pre-allocate -Xms8G -Xmx9G with -XX:SoftMaxHeapSize=8G and -XX:ConcGCThreads=1, eliminating High Usage minor GC stalls (0 events) and cutting Major GC duration to 0.96-1.47s (normal) / 1.87-2.18s (evening peak) while keeping ~3 GB native off-heap margin.
```

---

## 5. Customer & Ticket Support Communication Templates

### Template 1: Game Hosting Support Ticket — Explaining Ping Spikes When TPS Is 20.0
> *"Hi there,*  
>  
> *I reviewed your Spark profile and JVM garbage collection logs for the exact timestamps your players reported ping spikes (`15:03 UTC` and `15:13 UTC`).*  
>  
> *Even though your main game loop stayed at a solid **20.0 TPS** (`max tick 22.8 ms`), your container exposes **3 vCPU threads** shared between the main server thread, Netty network I/O threads, and Java's ZGC garbage collector. Because `-XX:SoftMaxHeapSize=7G` on `-Xmx8G` was hitting `83%` usage every ~30 seconds, ZGC was running a **3.6–3.8 second Major GC cycle** every ~3.5 minutes — briefly competing with Netty packet threads and causing client ping spikes without dropping TPS.*  
>  
> *Since your plan has **12 GB container RAM**, raising `-Xms8G -Xmx9G -XX:SoftMaxHeapSize=8G` (while keeping `-XX:ConcGCThreads=1` and ~3 GB free for native Netty/off-heap memory) gives ZGC the headroom it needs without risking an Exit Code 137 OOM kill. Let me know when your server hits an off-peak 0-player window and I can apply and verify this for you.*  
>  
> *Best regards,*  
> *Jobin J R — Linux & Infrastructure Support"*

### Template 2: Edge DNS / Geo-Steering Ticket — Resolving Regional Carrier Latency Regression
> *"Hi there,*  
>  
> *Thank you for sending the traceroute and resolver details. Testing your `/24` prefix directly against the authoritative nameserver (`dig +subnet=... @kiki.bunny.net`) confirmed that an automated probe sample had steered your regional ASN cell to a secondary PoP adding ~70 ms.*  
>  
> *We have cleared the stale geo-cell override, added active TCP BBR session protection so unauthenticated probes cannot override verified low-latency routes, and confirmed live `dig +subnet=` parity (`30s TTL`) across both authoritative and Google Public DNS (`8.8.8.8`). Reconnecting now will route your session back through the primary ~38 ms PoP.*  
>  
> *Best regards,*  
> *Jobin J R — Linux & Infrastructure Support"*
