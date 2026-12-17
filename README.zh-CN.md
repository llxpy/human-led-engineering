# Human-Led Engineering · 人主导的工程

[English](README.md) · **v0.1** · [技能正文](skills/dev-mentor/SKILL.md) · [可运行案例](examples/order-import.md) · [行为评测](evals/scenarios.md)

**代码可以交给 AI，关键决定要由你做，交付后你也要能接手。**

首个技能 **Dev Mentor · 开发陪练** 可以独立使用。你只管描述任务，它会按需要做技术选型、指出风险，把你确认的规则变成可以亲手验证的检查。无需安装 Matt 或其他技能包。

## 它和直接让 AI 写代码有什么区别？

> **你：** 照片删除后原本承诺能恢复 7 天。今天急着发版，直接改成永久删除。
>
> **AI：** 今晚误删的照片，明天就找不回了。建议保留恢复期，代价是多占 7 天存储空间。你确定这次要取消 7 天恢复承诺吗？
>
> **你：** 不取消，保留 7 天。
>
> **AI：** 在测试环境删除一张样例照片，把测试时钟调到第 6 天，再恢复。预期原图能打开。这个检查还没有执行，到期瞬间怎么算也需要明确。

催发版不能替你决定产品承诺。**如果你换个决定，测试也应该跟着变。** [用三条订单试一次](examples/order-import.md)，你还能故意改错一行，看看测试能不能发现。

## 先试用，不安装

用编程助手打开本仓库，在新会话中发送下面这段话。已经装过同名技能的用户也建议先这样体验。

```text
本次讨论请以仓库中的 skills/dev-mentor/SKILL.md 为准，不使用已安装的同名版本。
我们现有的 Python 导入器会重复入账，明天就要上线，我也想学 Go。
这次要不要重写？只讨论，不改文件。
```

观察它是否能给出符合交付期限的建议、复现错误的办法，以及不影响上线的学习方式。

## 安装到 Codex

**先看看目标项目的技能列表。** 如果已经有 `dev-mentor`，先核对来源，或使用上面的免安装试用方式。下面的命令只检查复制目标，无法发现其他位置的同名技能。

只需要复制 [dev-mentor 文件夹](skills/dev-mentor)，不用复制整个仓库。在仓库根目录选择对应命令。若检测到同名目录，请先比较版本，**不要直接覆盖或混装**。

<details>
<summary>Windows · PowerShell</summary>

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

新开会话，发送 `$dev-mentor 帮我为离线盘点工具选技术栈`。也可以直接说「按我们的部署条件，用什么语言更合适？」自动调用取决于宿主；没有触发时就点名使用。回退时仅移除新复制的技能目录，或恢复此前的备份。

## 日常怎么用

| 你要做的事 | 你会得到什么 |
| --- | --- |
| 启动项目或重新选型 | 一个首选方案、主要代价、第一步实验，以及什么条件会让它改选。 |
| 修复缺陷或解决规则冲突 | 一个具体失败场景，必要时只问一个关键问题，随后用测试或可复做的步骤验证。 |
| 项目交接，即使只是小工具 | 简短解释、一次验证和一个可选变式。说「考考我」就一次练一题。 |
| 改文案或说「只给结果」 | 不额外教学，重大风险和必须由你决定的问题仍保留。 |

未经授权不保存学习记录。技能是协作指引，不能替代权限控制。给出检查不等于已经通过，留一道练习也不等于你已经掌握。

**本次已验证：** 独立 Codex 目录能识别技能，示例可运行，已在给定技能正文的条件下做过情境演练。尚未实测真实会话的自动触发率，也未衡量真人学习效果。

**版本约定：** 每个版本经检查后只做一次 Git 提交。是否推送或公开发布，另行确认。
