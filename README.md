# Decision Grill

`decision-grill` is an agent skill for documentation-first decision grilling.

It starts from the spirit of Matt Pocock's `grill-me` and `grill-with-docs` skills: relentlessly stress-test a plan, sharpen domain language, and document important decisions. This skill narrows that pattern for owner/architect conversations by asking about consequences instead of low-level technical options, while resolving ordinary implementation branches internally.

It helps an AI agent stress-test a plan at functionality, domain, architecture, and guarantee level while resolving ordinary implementation branches internally. It is designed for users who want the agent to walk the full decision tree without being pulled into low-level choices such as file layout, helper placement, CI minutiae, or local test structure.

Install from a published GitHub repository with:

```sh
npx skills add https://github.com/<owner>/<repo> --skill decision-grill
```

Or install from the direct skill path:

```sh
npx skills add https://github.com/<owner>/<repo>/tree/main/skills/decision-grill
```

The skill file lives at:

```text
skills/decision-grill/SKILL.md
```
