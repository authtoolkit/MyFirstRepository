## GLOBAL OWNER INSTRUCTIONS

**NEVER TO RUN COMPLETE TEST SUITE, ONLY RUN TEST ON IMPACTED FILES AND THAT TOO NEVER RUN TEST WHICH ARE ALREADY PASSED. PERIOD**

These instructions apply to every current and future repository, project, machine, worker, ChatGPT and Codex session, automation, handoff and recovery run. They supersede older testing exceptions and worker availability guidance.

Check prior results before scheduling any test. Select only affected cases that have not passed. Keep passing evidence and resume at failed, interrupted or unexecuted cases. Never repeat a passing case on retry, restart, new lease, new commit or PR update. If a previous pass cannot be verified or reused, record the precise evidence gap and continue other eligible work. Do not claim an unverified pass, repeat it or widen the run. Carry this directive into plans, worker prompts, handoffs and recovery instructions.

Workers and execution leases are either **Busy** or **Free**. Only actual work in ChatGPT or Codex counts as Busy. When work stops for a blocked ticket or PR, approval, review or delivery gate, immediately mark its lease Free. It consumes no execution capacity. Keep its blocker, checkpoint, PR and history on the ticket. Immediately offer freed capacity to another eligible job under its own authority. A worker executing another ticket remains Busy. Preserve task isolation, concurrency limits and duplicate-execution safeguards. Verify conflicting runtime evidence before starting work.

## Open-source reciprocity

This Owner policy applies to every current and future AuthToolkit project, Scout, agent and worker.

- After each successful third-party open-source clone, star the original public repository once from the authorized AuthToolkit account. Verify the star and keep existing stars. Reconcile earlier clones from checkout or acquisition evidence. A discovery, dependency, queued URL or document alone is insufficient.
- Preserve authorship, license terms, copyright and notices. When we improve upstream code, submit the shareable changes and focused validation to its maintainers through their contribution process, normally a pull request. Report reproducible defects with a minimal example. Use private security reporting for vulnerabilities.
- Exclude secrets, personal and customer data, proprietary code and internal details. Respect project rules and disclosure limits. Never publish restricted material.
- Record the canonical URL, revision, license, clone evidence, account, dated star verification and upstream issue or contribution links in the private Knowledge Hub. Record blocked actions and retry only unresolved items. Never claim unverified success.
