## 🧵 Concurrency & Scalability Improvements (Fork of Rasa)

This fork explores runtime performance enhancements in **Rasa’s concurrency model**, focusing on separating **CPU-bound** and **I/O-bound** workloads.  

### 🔹 Key Contributions
- **Async Handling in Message Processing**  
  - Profiled `handle_message` to identify redundant `await` points.  
  - Proposed batching tracker updates to reduce I/O overhead.  

- **Network I/O in Action Server Calls**  
  - Optimized payload structure to reduce network latency.  
  - Suggested retry & timeout logic for transient failures.  

- **CPU vs. I/O Bound Analysis**  
  - Benchmarked model inference (CPU-heavy) vs. tracker/action server calls (I/O-heavy).  
  - Evaluated multi-threading and async event loop trade-offs under load.  

### 🚀 Outcome
These experiments demonstrated potential throughput gains by reducing contention on trackers, minimizing unnecessary blocking, and improving async handling for high-concurrency chat scenarios.
