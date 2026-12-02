# Codex

快照日期：2026-11-25。

来源：

- https://learn.chatgpt.com/docs/agent-configuration/agents-md
- https://learn.chatgpt.com/docs/config-file/config-advanced （Project instructions discovery）
- https://learn.chatgpt.com/docs/build-skills
- https://agentskills.io/specification （开放规范；Codex skill 页写明 skills 建在这套规范上）

## 指令文件

会话开始时建一条指令链，一次运行建一次。TUI 里通常是每次启动会话建一次。

顺序：

1. 全局。Codex home 默认 `~/.codex`，可用 `CODEX_HOME` 改。这一层先看 `AGENTS.override.md`，否则看 `AGENTS.md`。只用第一份非空文件。
2. 项目。从项目根（通常是 Git 根）走到当前工作目录。找不到项目根时只查当前目录。每一层按 `AGENTS.override.md`、`AGENTS.md`、再 `project_doc_fallback_filenames` 里的名字查找。每层最多收一份。
3. 合并。从根往下拼接，文件之间空行隔开。更靠近当前目录的文件出现得更晚，因此盖过更早的指导。

空文件跳过。搜到当前目录即停，当前目录之下的 `AGENTS.md` 不进入这条链。页面原句：“Codex stops searching once it reaches your current directory”。

体积有两处说法，审查时要一起看：

- AGENTS.md 页：合并体积达到 `project_doc_max_bytes` 就停止继续加入，默认 32 KiB。原句：“stops adding files once the combined size reaches the limit defined by `project_doc_max_bytes` (32 KiB by default)”。
- Advanced configuration 的 Project instructions discovery：`project_doc_max_bytes` 的说明是 “how much to read from each `AGENTS.md` file”。同一页把 `project_doc_fallback_filenames` 写成 `AGENTS.md` 缺失时再试的文件名。

回退文件名在 `~/.codex/config.toml` 里设置。设了之后，每一层的查找顺序是 `AGENTS.override.md`、`AGENTS.md`、然后列表里的名字。不在列表里的文件名不参与指令发现。

项目根由从工作目录向上遇到的标记决定，默认是含 `.git` 的目录。`project_root_markers = []` 时把当前目录当作项目根，不再向上找。

反引号路径、`.claude/rules`、`.agents/rules` 都没有出现在这次打开的 AGENTS.md 页和 skill 页里。指令发现写的是上面这条链。

## Skills

Codex 先放每个 skill 的 name、description，以及文件路径。决定使用时再读完整 `SKILL.md`。原句：“Skills use progressive disclosure to manage context efficiently.” 初始列表默认最多占上下文窗口的 2%，窗口大小未知时是 8,000 字符。技能很多时先缩短 description，仍放不下就可能省略一部分并给出警告。`skills.max_context_tokens` 可把这份列表的预算改到最多 10,000 tokens。这个预算只约束初始列表；选中某个 skill 后仍读它的完整 `SKILL.md`。

仓库内从当前工作目录向上扫到仓库根，每一层的 `.agents/skills`。同名不合并，选择器里可以同时出现。也跟随 symlink。位置表：

| 范围 | 位置 |
| --- | --- |
| REPO | `$CWD/.agents/skills`，以及其上直到 `$REPO_ROOT/.agents/skills` |
| USER | `$HOME/.agents/skills` |
| ADMIN | `/etc/codex/skills` |
| SYSTEM | 随 Codex 附带，含 `skill-creator`、`skill-installer` |

`SKILL.md` 必须有 `name` 和 `description`。这次打开的 build-skills 页没有再写 description 的字符上限或必须单行。开放规范（同日）把 `description` 写成必填、非空、最多 1024 字符；`name` 最多 64 字符，小写字母、数字、连字符，且必须和父目录名一致。规范字段还有可选的 `license`、`compatibility`（最多 500 字符）、`metadata`、`allowed-tools`。

显式调用：CLI 或 IDE 里用 `/skills` 或 `$`。隐式调用靠 description 匹配。`agents/openai.yaml` 里 `policy.allow_implicit_invocation` 默认 `true`；设为 `false` 后仍可用 `$skill` 显式调用。

`[[skills.config]]` 可按绝对 `path` 或 `name` 关闭某个 skill，多条匹配时最后一条生效。项目受信任的 `.codex/config.toml` 里 `[skills.bundled] enabled = false` 可关掉当前项目的全部内置 system skills。

这次打开的两页没有写 Codex 会执行 skill 正文里的 `` !`command` ``。

## 审查时单独核对的句子

- 32 KiB 是“合并链”还是“每个文件”，两页用词不同。
- description 的 500 字符、单行，不是 2026-11-25 这几页上的原句。同日开放规范写的是 1024 字符。
- skill 扫描写的是从 cwd 向上。页内没有写 cwd 之下的 `.agents/skills` 会在启动时出现。
