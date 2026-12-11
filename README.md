<h1 align="center">Backend &amp; Systems Engineering</h1>

<p align="center">Storage engines · Network services · Backend tooling</p>
<p align="center">
  <code>Go</code> · <code>C++</code> · <code>Python</code> · <code>TypeScript</code>
</p>
<p align="center">
  <a href="https://leetcode.com/u/iXX8v6BHpE/"><strong>LeetCode</strong></a> &nbsp;·&nbsp;
  <a href="https://codeforces.com/profile/Dean_Rank_2"><strong>Codeforces</strong></a>
</p>

---

I build backend systems and explore what happens under the hood when a service restarts, a connection drops, or work has to be retried.

## Selected projects

### 🗄️ [HallownestKV](https://github.com/dean-2/HallownestKV) · Key-value storage
- Go server with write-ahead log recovery and HTTP and TCP interfaces.
- Separate storage experiments cover SSTables, compaction, and a C++ Bloom filter. Raft runs as an in-memory prototype.

### 🔐 [urGuard](https://github.com/dean-2/urGuard) · Secure messaging
- Multi-node messaging prototype with hybrid post-quantum encryption.
- Key rotation and a verifiable audit trail for inspecting key lifecycle events.

### 🧭 [JobPilot](https://github.com/dean-2/Job-Search) · Job discovery and tracking
- Matches job listings against verified candidate profiles and tracks applications.
- Go API, Python worker, and React dashboard support résumé drafting and PDF export.

### ☁️ [CloudLedger](https://github.com/dean-2/cloudledger-devops-capstone) · Cloud cost auditing
- FastAPI and React capstone for tracking cloud costs and identifying idle resources.
- Terraform and Helm for infrastructure and deployment, GitHub Actions for CI, and Prometheus/Grafana for monitoring.
