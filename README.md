# Solibo Home for Claude

This repository owns the Claude plugin, published in the Claude directory as [Solibo Home](https://claude.ai/plugins/id/7b09ce2e-d3c1-45e5-914a-130728ed42f8%40anthropic-plugin-directory). Users install it from that listing. Make changes to its manifest, skills, listing and release notes in [solibo-home](solibo-home/). Submit that folder to the Claude directory.

For a release, update the Claude manifest version and changelog together and open a pull request against main. CI validates the package with Claude Code. The MCP service and ChatGPT plugin have their own repository and release process.

Earlier versions are documented in the [release history](CHANGELOG.md).

## Directory review

Use the public repository and the `solibo-home/` subdirectory for the existing listing. Keep developer commands and eval files at the repository root. The listing README describes what users can ask, what the service receives, how changes are confirmed and where to get help.

Run the pinned validator in CI and check the installed component inventory. During submission, use the portal’s **Validate** action on the release commit. Provide a sample-data account through Anthropic’s private reviewer channel and exercise the three example requests with that account. Only the portal can report the hosted scan and review decision.

[Pre-submission checklist](https://claude.com/docs/plugins/pre-submission-checklist) · [Publish a plugin](https://code.claude.com/docs/en/plugins/publish) · [Manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference) · [Skill references](https://code.claude.com/docs/en/skills) · [Directory policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy)
