# Contributing to GearTrain Community

Thank you for helping improve the GearTrain community. This repository
contains examples, the agent skill, client setup, and product feedback
resources. The hosted platform source is not part of this repository.

## What We Accept

- Workflow examples and recipes for GearTrain jobs.
- Agent prompts and prompt patterns.
- Improvements to the GearTrain agent skill.
- Client setup corrections and additions.
- Documentation fixes.
- Reproducible bug reports.
- Clear feature requests in Discussions.

## What We Cannot Accept

- Changes to the hosted platform source.
- Code copied from another project without a compatible license.
- Secrets, API tokens, private logs, or personal data.
- Examples that require unavailable packages or unsafe runtime behavior.
- Promotional content unrelated to GearTrain.

## Before You Start

- Check the documentation and existing examples first.
- Open an issue or discussion before a large change.
- Keep each contribution focused on one problem.
- Ask before adding a new client, integration, or directory.
- The agent skill in `skills/geartrain/SKILL.md` is a published copy. Propose
  skill changes through an issue or discussion so they can be made upstream.
- `EXAMPLES.md` is generated from the docs site. Propose example changes
  upstream through an issue or discussion; do not edit it directly.

## Proposing Examples

Open an issue or discussion to propose an example. If accepted, the canonical
version is added to the docs site and appears in the generated `EXAMPLES.md`
index.

A proposal should state:

- What the automation does.
- How it starts: schedule, webhook, or manual run.
- Which secrets or environment variables it needs.
- What it reads and writes.
- The expected result.
- The failure behavior.
- Any limits or assumptions.

Examples should be realistic, small, and safe to run in a test account.

## Testing

Run the example in a test account before opening a pull request. Include the
expected console output or a short description of what a successful run looks
like.

If the example requires manual setup, document it.

## Secrets and Privacy

- Never commit real credentials.
- Use placeholders such as `SLACK_WEBHOOK_URL`.
- Redact account IDs, file contents, and personal data from logs.
- Do not include another person's data in an issue or pull request.

## Licensing

Contributions to this repository are accepted under the MIT license. See
[LICENSE](LICENSE).

By contributing, you confirm that you have the right to submit the work and
that it can be distributed under that license. Include attribution when you
adapt third-party material.

## AI-Assisted Contributions

AI-assisted work is welcome. You are responsible for reviewing, testing, and
understanding what you submit. Do not submit generated code or text that you
cannot explain or verify.

## Pull Requests

- Keep the change small and focused.
- Describe what changed and why.
- Link related issues or discussions.
- Include the expected result and how you tested it.
- Be prepared for edits, follow-up questions, or rejection.

Maintainers may edit or close contributions that do not fit the repository.

## Code of Conduct

All participation is covered by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
Report concerns privately as described there.
