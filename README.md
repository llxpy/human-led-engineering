# Human-Led Engineering

[简体中文](README.zh-CN.md) · **v0.2** · [Dev Mentor](skills/dev-mentor/SKILL.md) · [Try the example](examples/order-import.md) · [Behavior checks](evals/scenarios.md)

**Let AI write the code. Keep the ability to explain it, challenge it and take it over.**

Dev Mentor is a single, standalone skill for AI-assisted development. It helps you choose an approach, keeps consequential decisions with you, and turns those decisions into checks you can repeat. No other skill pack, account system or project tracker is bundled.

## What changes in a conversation?

> **You:** We promised seven days to restore deleted photos. The release is today. Make deletion permanent now.
>
> **Dev Mentor:** An accidental deletion tonight would be irreversible tomorrow. I recommend keeping recovery, at the cost of seven days of storage. Are you explicitly changing the recovery promise for this release?
>
> **You:** No. Keep the seven days.
>
> **Dev Mentor:** In a test environment, delete a sample photo, advance the test clock by six days and restore it. Expect the original to open. This check has not run; the exact expiry boundary still needs a definition.

The assistant should not decide the policy from urgency. Once you decide, the **test should change with your answer**. [Try two outcomes for the same three orders](examples/order-import.md) and deliberately break one.

## Try it without installing

Open this checkout in a new coding session and send the following. This is the safest preview if another `dev-mentor` is already installed.

```text
Use the local instructions in skills/dev-mentor/SKILL.md for this discussion only.
Our existing Python importer posts duplicate orders. We ship tomorrow, and I want
to learn Go. Should we rewrite it? Do not edit files.
```

Expect a recommendation grounded in delivery constraints, a way to reproduce the failure, and a way to learn without risking tomorrow’s release.

## Install in Codex

**Before copying:** check the skill list in the project where you will use it. If `dev-mentor` already appears, compare its source or use the preview above. These commands protect only the destination folder; they cannot detect copies in other locations.

Copy **only** the [dev-mentor directory](skills/dev-mentor) into the `skills` directory of your Codex home. Run one of the following from the root of this checkout. If the destination exists, stop and compare versions; do not merge two installations.

<details>
<summary>PowerShell</summary>

```powershell
$root = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$dest = Join-Path $root 'skills/dev-mentor'
if (Test-Path -LiteralPath $dest) {
    throw "Already installed: $dest"
} else {
    New-Item -ItemType Directory -Force -Path (Split-Path $dest) -ErrorAction Stop | Out-Null
    Copy-Item -LiteralPath './skills/dev-mentor' -Destination $dest -Recurse -ErrorAction Stop
}
```

</details>

<details>
<summary>macOS / Linux</summary>

```sh
dest="${CODEX_HOME:-$HOME/.codex}/skills/dev-mentor"
if [ -e "$dest" ] || [ -L "$dest" ]; then
  printf 'Already installed: %s\n' "$dest"
else
  mkdir -p "$(dirname "$dest")" && cp -R ./skills/dev-mentor "$dest"
fi
```

</details>

Start a fresh session and try `$dev-mentor Help me choose a stack for a small offline inventory tool.` You can also ask naturally, for example: “Which language fits our deployment constraints?” Automatic selection depends on the host. If it does not trigger, name the skill explicitly. To roll back, remove only the folder you copied, or restore your previous copy.

## How much explanation?

For a focused question, expect up to three short sentences by default: an answer, one example and a check. No level selection. Dev Mentor adapts to the evidence for the current concept. For example, when checking an order importer:

| You say | What changes |
| --- | --- |
| “What does idempotent mean?” | Walk through importing A(100) twice and checking for one entry totaling 100. |
| “Sequential retries passed. What next?” | Skip the definition. Try two simultaneous requests and check for a duplicate. |
| “Slow down. Why could it write twice?” | Zoom in: both requests check before either writes. Both see nothing, then each writes. |

Ask for more detail, a different example or just the result at any time. A title, jargon or a copied answer does not determine your level. Progress is not tracked across projects by default.

## Working agreement

| Situation | What to expect |
| --- | --- |
| Starting a project or reconsidering a stack | One recommendation, the trade-off, the first experiment and what could change the choice. |
| Fixing a bug or resolving a conflicting rule | A concrete failure case, one decision if needed, then a test or repeatable check. |
| Handing over a project, however small | A short explanation, a check and one optional variation. Ask “quiz me” for one question at a time. |
| Editing a label or asking for just the result | No lesson. Material risks and unresolved decisions still matter. |

Notes are opt-in; there is no automatic learning profile. These are instructions, not an access-control mechanism. A suggested check is not a passing test, and an offered exercise is not proof of learning.

**Verified for this preview:** discovery in an isolated Codex home, the runnable example and scenario rehearsals with the skill instructions supplied. Live automatic selection and learning outcomes have not been measured.

**Release convention:** maintainers verify, commit once per version, then push and verify the remote in the same session. Retry a failed push without another commit. This does not grant the skill permission to publish user projects.
