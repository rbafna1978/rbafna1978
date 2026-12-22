# hey, i'm rishit

MS CS at Arizona State, graduating May 2027. I build backend and ML systems, and the part I care about most is the one nobody demos: what happens when things fail.

Looking for 2027 new grad roles in **backend, ML infrastructure and distributed systems**. Open to relocating.

[portfolio](https://rishitbafna.vercel.app) · [linkedin](https://linkedin.com/in/rishit-bafna) · [bafnarishit@gmail.com](mailto:bafnarishit@gmail.com)

---

## the corrections page

Two of my projects used to claim things I had never measured. So I measured them.

```diff
- distributed-kv-store   "zero data loss, sub-5ms latency"
+ distributed-kv-store   0 of 4,000 acknowledged writes lost · new leader in 20 of 20 kills (was 2 of 20) · writes 49ms → 16ms

- RiskStream             "0.94 PR-AUC, p99 under 50ms"
+ RiskStream             0.929 PR-AUC on held-out data, after fixing a label leak · p99 under 50ms up to 600 req/s (was 225)
```

Smaller numbers, but every one of them has a test or a benchmark file behind it.

---

## what i'm building

| project | what it is | the number |
|---|---|---|
| [**distributed-kv-store**](https://github.com/rbafna1978/distributed-kv-store) | Raft in Java with an fsynced log, snapshots and linearizable reads, plus tests that SIGKILL and partition a 5-node cluster | 0 of 4,000 writes lost |
| [**RiskStream**](https://github.com/rbafna1978/RiskStream) | Real-time fraud detection: point-in-time features, XGBoost with an Isolation Forest score, drift-triggered retraining | 0.929 PR-AUC, held-out |
| [**f1_strategy**](https://github.com/rbafna1978/f1_strategy) | 20-car multi-agent RL for pit strategy, with PPO written from scratch over 188K laps from 172 races | still in the pits (training) |
| [**c-compiler**](https://github.com/rbafna1978/c-compiler) | A C-like language with shape-checked tensors that compiles to LLVM IR, where `grad()` is an AST transform | 3.04x on fused ops |
| NBA outcome prediction *(team)* | Leak-free player ratings (RAPM) from 8 seasons of play-by-play, rebuilt weekly | 68% on 3,690 held-out games |
| FOCUS *(team, LLM agents)* | Does clustering an agent's failures before feedback help it improve? | 22% vs 41%. our idea lost |

---

## three things i'd bring up before you asked

<details>
<summary><b>The label leak was hiding in three places</b> (RiskStream)</summary>
<br>

The merchant fraud rate feature was computed over every row, so it quietly knew the future. Then I found two more: early stopping, calibration and the decision threshold were all fitted on the test split. The fix was a time-based 64/16/20 split, a 7-day delay before a label counts as known, and tests that fail if any feature reads a future label. PR-AUC went from 0.937 to 0.929. The leaky feature turned out to add nothing at all.

</details>

<details>
<summary><b>The election that never happened</b> (Raft)</summary>
<br>

During a partition test, the majority side cycled through terms without ever electing a leader. The node with the most up-to-date log kept resetting its election timer every time a stale candidate asked it for a vote, so it never ran itself. The fix: only reset the timer when granting a vote or hearing from the current leader. The linearizability test caught it, and now it guards against it.

</details>

<details>
<summary><b>A "hard on tires" driver was actually a fast car</b> (F1)</summary>
<br>

I scored tire management as the slope of lap time against tire age. It looked clean until I noticed every driver in a fast car came out "hard on tires," because a fast car wears its tires visibly no matter who drives it. Comparing each driver only to their teammate in the same race (same machinery) isolated the human part, and Perez and Bottas flipped to "easy" right away.

</details>

---

## how a write survives a crash

```mermaid
sequenceDiagram
    participant C as client
    participant L as leader
    participant F as followers
    C->>L: SET k v (with request id)
    L->>L: append to log + fsync
    L->>F: AppendEntries
    F->>F: append + fsync
    F-->>L: ok (majority)
    L->>L: commit, apply to state machine
    L-->>C: ok
```

If the leader dies anywhere in there, the client retries with the same request id, and the write is applied exactly once.

---

## smaller things

- [**easymon**](https://github.com/rbafna1978/easymon): a macOS terminal monitor that explains memory pressure in plain English
- [**AI Interview Coach**](https://interview-helper-three.vercel.app): live transcription in the browser that scores STAR structure, filler words and pacing
- [**GitHub Dependency Visualizer**](https://github.com/rbafna1978/github-dependency-visualizer): draws a repo's dependency graph and flags cycles and vulnerabilities

---

## where i've shipped production code

**J. Miller Custom Cues** · Aug to Dec 2025
3D product configurator in Three.js and React that cut design revision cycles by 35%, on a PostgreSQL and Stripe backend that handled 100+ orders.

**Winssoft Technologies** · May to Jul 2025
Cut a dashboard from 8s to 2s with composite indexes and materialized views, and added idempotency checks to a payment service handling 5K+ transactions a day.

---

## stack

```
languages   Python  Java  C++  TypeScript  JavaScript  SQL
backend     FastAPI  Node.js  Express  gRPC  Protocol Buffers
ml          PyTorch  XGBoost  scikit-learn  pandas  MLflow
data        PostgreSQL  Redis  MongoDB
infra       Docker  GitHub Actions  Linux  Slurm
frontend    React  Next.js  Three.js  Tailwind
```

## papers that turned into code

- [Raft](https://raft.github.io/raft.pdf): I built it, then broke it on purpose
- [Explainable RL for F1 Race Strategy](https://arxiv.org/abs/2501.04068) (Imperial and Mercedes, SAC'25): I thought it left a lot on the table, so I built a 20-car version

Also on the shelf: Dynamo, Bigtable, GFS, MapReduce.

---

## off the clock

F1, NBA, cricket and soccer, plus Marvel. Currently watching The Mentalist. Self-appointed film critic and sports analyst. F1 and the NBA are both distributed systems with worse uptime.
