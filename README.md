# Correctness in Complex Systems: Diagnosis, Repair, and Automation

I help open-source maintainers check whether a complex system meets a functional or security requirement. The starting point is a clear account of what the system must do, including what should happen when something fails.

I turn that requirement into a check and trace the components that can affect the result. That tells me where the behavior first diverges and how far a repair needs to reach. Sometimes a guard at a single ownership transfer is enough. Sometimes the contract between a compiler and its callers has to change. I leave maintainers with an automated check they can run as the system evolves.

## Selected work

- **Wasmtime.** A trap could interrupt the transfer of a live fiber. I traced who owned the fiber during the handoff, used fault injection to check cleanup, and added a guard around the vulnerable interval. Upstream merged the fix and kept a WAST regression for the observable behavior. [Handoff fix](https://github.com/bytecodealliance/wasmtime/pull/14620) · [Test follow-up](https://github.com/bytecodealliance/wasmtime/pull/14681)
- **DuckDB.** A SQL `BETWEEN` expression must follow the same NULL semantics across execution paths. I traced inconsistent results through expression evaluation and statistics-based rewrites. The merged fix covers both paths and includes regression tests. [DuckDB #25394](https://github.com/duckdb/duckdb/pull/25394)
- **WasmEdge.** LLVM could abort when a tail call returned more values than the target's registers could hold. I changed the calling convention so same-type tail calls pass along a caller-owned result buffer, keeping stack use constant through deep recursion. WasmEdge merged [#5440](https://github.com/WasmEdge/WasmEdge/pull/5440) and included the fix in [WasmEdge 0.19.0-rc.2](https://github.com/WasmEdge/WasmEdge/releases/tag/0.19.0-rc.2).
- **Lean 4.** A replacement proof can compile and still introduce an assumption into a downstream theorem. I built Lean Semantic Factory to trace those dependencies and check the axioms after a local replacement. In two published experiments, one replacement passed the audit and the other exposed a missing mathematical premise. [Proof-replacement experiments](https://github.com/Byte-Naut/lean-semantic-factory#readme)

## What I want to automate

My next goal is to reduce the time and cost of tracing a requirement through a codebase, diagnosing a failure, and checking a proposed repair. I welcome collaboration with open-source organizations working on these problems. A useful place to start is a repository, a precise statement of the expected behavior, and an issue where that behavior is difficult to verify.

[Case studies](https://github.com/Byte-Naut/systems-work) · [Working together](https://github.com/Byte-Naut/systems-work/blob/main/WORKING_TOGETHER.md) · [Email](mailto:Byte-Naut@proton.me)
