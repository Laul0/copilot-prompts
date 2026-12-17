# Text Humanizer for GitHub Copilot

![Text Humanizer comparing style scores in Microsoft 365 Copilot Chat](./assets/demo.png)

## Summary

Edit French or English prose for clarity and a natural voice while preserving
the writer's meaning. The skill works with human-written and AI-generated text
and leaves wording unchanged when it already works.

## Skill 💡

The complete instructions are in [`SKILL.md`](./SKILL.md). Install the skill
with its [reference files](./references/), which provide language-specific
editorial cues and guidance for voice matching.

### Trigger Phrases

- *"Humanize this text"*
- *"Make this sound natural"*
- *"Humanise ce texte"*
- *"Rends ça naturel"*
- *"Make this sound like me"*

## Description ℹ️

The skill identifies the text's purpose and audience, edits only where useful,
preserves the writer's voice, and checks the result against the original. By
default, it returns only the edited text. You can also request a light edit,
full rewrite, review without rewriting, comparison, subjective style score, or
voice matching. Voice matching requires a representative writing sample.

The skill is limited to French and English. Its style score is subjective and
does not identify whether text was written by a person or AI. Review the
result before using it, especially where factual or technical accuracy
matters. Do not submit confidential or sensitive text without considering
your organization's policies.

Editorial diagnostics are independently adapted from
[blader/humanizer](https://github.com/blader/humanizer).

### Microsoft 365 Admin Center

The following screenshot shows the installed Text Humanizer plugin and its
skill in the Microsoft 365 Admin Center:

![Text Humanizer plugin and skill in Microsoft 365 Admin Center](./assets/admin-center.png)

### Copilot in SharePoint

Text Humanizer can appear under Enterprise skills in the Copilot panel. Open
the panel's **...** menu, select **Plugins**, and enable Text Humanizer when
available. Check the skill indicator in the response to confirm it was used.
See the [manual test cases](./tests/cases.md) for installation and validation
guidance.

![Text Humanizer listed under Enterprise skills in Copilot in SharePoint](./assets/sharepoint-enterprise-skills.png)

For example, ask Copilot to use Text Humanizer to review the current page and
return a revision without updating it:

![SharePoint page text and a suggested revision in the Copilot panel](./assets/sharepoint-page-example.png)

## Contributors 👨‍💻

[Laurent Sittler](https://github.com/Laul0)

## Version history

Version|Date|Comments
-------|----|--------
1.0|December 17, 2026|Initial release

## Instructions 📝

1. Copy [`SKILL.md`](./SKILL.md) and the entire
   [`references`](./references/) folder into your repository's
   `.github/skills/text-humanizer/` folder.
2. Open the repository in Visual Studio Code and start GitHub Copilot Chat in
   an environment that supports agent skills.
3. Ask *"Make this sound natural"* or *"Humanise ce texte"* and provide the
   text. For voice matching, also provide a representative writing sample.
4. Review the result against the original. See the [manual test cases](./tests/cases.md)
   for examples of supported modes and checks.

### Customization 🚀

Request a mode in natural language or use `--light`, `--full`, `--review`,
`--compare`, `--score`, or `--voice`. Specify your audience, channel, register,
or regional variety when these are important.

## Prerequisites

- [GitHub Copilot](https://copilot.github.com/) with access to agent skills
- [Visual Studio Code](https://code.visualstudio.com/) with GitHub Copilot

Availability and licensing depend on the Copilot product and account. The
[manual test cases](./tests/cases.md) describe additional Microsoft 365
surfaces and their prerequisites; installation on one surface does not verify
availability on another.

## Help

We do not support samples, but this community is always willing to help, and we want to improve these samples. We use GitHub to track issues, which makes it easy for community members to volunteer their time and help resolve issues.

You can try looking at [issues related to this sample](https://github.com/pnp/copilot-prompts/issues?q=label%3A%22sample%3A%20text-humanizer%22) to see if anybody else is having the same issues.

If you encounter any issues using this sample, [create a new issue](https://github.com/pnp/copilot-prompts/issues/new).

Finally, if you have an idea for improvement, [make a suggestion](https://github.com/pnp/copilot-prompts/issues/new).

## Disclaimer

**THIS CODE IS PROVIDED *AS IS* WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**

![](https://m365-visitor-stats.azurewebsites.net/copilot-prompts/copilotprompts-skill-text-humanizer)
