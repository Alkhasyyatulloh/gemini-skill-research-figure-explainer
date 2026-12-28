# Research Figure Explainer Skill for Gemini

A research figure explainer skill for Gemini that explains research figures accurately for non-expert audiences.

This research figure explainer is for creators and builders who use Gemini and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable research figure explainer workflow instead of improvising each time.

**Platform:** for Gemini  
**Tier:** Intermediate (Sedang)

> Independent project for Gemini. Not official and not endorsed by Gemini.

## What it produces

A complete research figure explainer deliverable: read axes, units, legend first; state what was measured and n; describe pattern without overclaiming; caveats: correlation, limits, uncertainty; one-sentence takeaway.

## Install

To install this research figure explainer: paste `GEM.md` as the system instruction when creating a Gem for Gemini, or as the first instruction in a Gemini chat, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (figure and caption; paper context; audience level; language en/id), then ask it to run the research figure explainer workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Chart for blog post.

Output (shortened):

> Plain-language explainer.

See `examples.md` for three worked examples.

## Guardrails

- Never claim causation from correlation.
- Quote numbers exactly as shown.

## FAQ

**Is this research figure explainer official?** No. It is an independent, MIT-licensed skill for Gemini, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [One Sentence Video Director Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-one-sentence-video-director)
- [CVE Security Brief Triage AI Agent Skill](https://github.com/Alkhasyyatulloh/ai-agent-skill-cve-security-brief-triage)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
