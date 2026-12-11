# AI for ADHD

This repository holds research and design documents for an AI system that helps a person with ADHD start tasks and check that they did them. The system is one daily loop: capture, choose, cue, start, check, close, and learn.

## Contents

- [Research findings](research/ai-adhd-systems-findings.md): what research, clinical guidance, existing tools, and first-hand reports say about AI systems for ADHD. It ends with design principles, a unified system design, and a scope for a one-week build.
- [Capture-to-cue MVP build plan](design/capture-to-cue-mvp-plan.md): a five-day plan to build the first four steps of the loop as a Python service with a Telegram bot.
- [AutoADHD reuse review](design/autoadhd-reuse-review.md): which parts of the open source [AutoADHD](https://github.com/uetzel/AutoADHD) project to copy, adapt, or skip.
- [Evaluation plan](evaluation/measuring-the-system.md): a single-case test that shows if the system helps, with three low-effort measures and a decision rule.

## Notes

- These documents were drafted with Claude, an AI assistant from Anthropic.
- The documents are research notes, not medical advice. Most claims about AI for ADHD are untested hypotheses. Each claim in the research findings has an evidence label.

## License

The documents in this repository are licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](LICENSE). You can share and adapt them for any purpose if you give credit and link to the license. Quotes from other authors and linked material keep their own licenses.

To contribute, see [CONTRIBUTING.md](CONTRIBUTING.md).
