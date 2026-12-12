# Evidence Grid

A lightweight workflow for verifying AI-assisted and other multi-step work. It helps teams answer three questions: what actually worked, where did a failure first appear, and what is the smallest useful check?

Start with [SKILL.md](SKILL.md). Use it in your existing plan or issue tracker, or supply it as instructions to a compatible coding assistant. It does not install code, require a model vendor, authorize testing or add a launch gate.

## v8.2.1

This is the public, task-agnostic edition of the workflow, with two lightweight pilot additions:

- **Before work:** Name the assumption most likely to kill the plan, the cheapest check that could disprove it, and when to stop or change course.
- **After a confirmed failure:** Record the evidence, reusable rule and linked regression test or sanitized fixture in the same Grid row.

The v8.2 regression method remains: pick the last verified comparable pass, find the first material divergence, and propose the smallest test that can distinguish the explanations. Keep offline results separate from live readiness and verify the intended consumer's outcome.

Optional companion: [Delivery Roadmap](https://github.com/dmitry9g/delivery-roadmap) for planning and tracking the final outcome.

## License

[MIT](LICENSE).
