## GLOBAL OWNER INSTRUCTIONS

**NEVER TO RUN COMPLETE TEST SUITE, ONLY RUN TEST ON IMPACTED FILES AND THAT TOO NEVER RUN TEST WHICH ARE ALREADY PASSED. PERIOD**

These instructions apply to every current and future repository, project, machine, worker, ChatGPT and Codex session, automation, handoff and recovery run. They supersede older testing exceptions and worker availability guidance.

Check prior results before scheduling any test. Select only affected cases that have not passed. Keep passing evidence and resume at failed, interrupted or unexecuted cases. Never repeat a passing case on retry, restart, new lease, new commit or PR update. If a previous pass cannot be verified or reused, record the precise evidence gap and continue other eligible work. Do not claim an unverified pass, repeat it or widen the run. Carry this directive into plans, worker prompts, handoffs and recovery instructions.

Workers and execution leases are either **Busy** or **Free**. Only actual work in ChatGPT or Codex counts as Busy. When work stops for a blocked ticket or PR, approval, review or delivery gate, immediately mark its lease Free. It consumes no execution capacity. Keep its blocker, checkpoint, PR and history on the ticket. Immediately offer freed capacity to another eligible job under its own authority. A worker executing another ticket remains Busy. Preserve task isolation, concurrency limits and duplicate-execution safeguards. Verify conflicting runtime evidence before starting work.
