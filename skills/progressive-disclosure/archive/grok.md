# Grok Build

快照日期：2026-11-25。

来源是本机已安装的用户指南，没有这次核对到的公开 URL：

- `~/.grok/docs/user-guide/12-project-rules.md`
- `~/.grok/docs/user-guide/08-skills.md`
- `~/.grok/docs/user-guide/05-configuration.md` 的 Harness compatibility

启动加载项目指令需要文件夹信任（`--trust` 或交互授予）。

## 指令文件

每个目录里认这些名字，指南列出的顺序是 `Agents.md`、`Claude.md`、`CLAUDE.md`、`CLAUDE.local.md`、`AGENT.md`、`AGENTS.md`。一个目录里匹配到的每一份都加载。原句：“Grok loads every matching file in a directory, so a folder that contains both `AGENTS.md` and `CLAUDE.md` contributes both.” 大小写不敏感的文件系统上，解析成同一个文件的名字（如 `Agents.md` 与 `AGENTS.md`）去重，只算一次。

Claude 兼容默认开启时，还会扫用户目录 `~/.claude/` 里的这些文件名，并在每一层看 `.claude/CLAUDE.md` 和 `.claude/CLAUDE.local.md`。Cursor 兼容开启时，用户目录 `~/.cursor/` 同样扫这些名字。文件名列表里没有 `GEMINI.md`。

Git 仓库里从仓库根走到当前工作目录，含两端。不在仓库里时只看当前目录。更深的文件排在后面，冲突时后出现的优先。启动时还只加载目标在仓库内的符号链接；没有仓库、`core.worktree` 把工作树移开、或仓库标记落在家目录或文件系统根时，改用当前工作目录。去读、列出或编辑启动集合之外的目录时，会发现那里的指令文件，并在它们和任务相关时读入。

被 `.gitignore` 忽略的文件在发现时跳过。因此一份被忽略的 `CLAUDE.local.md` 进不了 Grok 的上下文。作为顶层指令文件，只认上面的文件名，不认 `AGENTS.local.md` 这类自造名字。

项目指令文件整份加载。原句：“Grok loads each project instruction file in full; there is no character cap and no truncation.”

这两页没有写 `@path` 会展开。

## 规则目录

从仓库根到当前目录的每一层，另外扫描：

| 位置 | 说明 |
| --- | --- |
| `<dir>/.grok/rules/` | 始终扫描 |
| `<dir>/.claude/rules/` | Claude 兼容，可关 |
| `<dir>/.cursor/rules/` | Cursor 兼容，可关 |

家目录规则在项目文件之前，顺序是 `$GROK_HOME/rules/`（默认 `~/.grok/rules/`）、`~/.claude/rules/`、`~/.cursor/rules/`，然后 `[paths] extra_rule_dirs`。每个规则目录内按文件名字母序。指南没有写 `paths` frontmatter 会把这些文件改成懒加载。

“subdirectories are not scanned” 这句写在 `[paths] extra_rule_dirs` 上：列出的目录里直接一层的 `*.md` 会加载，子目录不扫。项目规则目录被写成每一层的 `.grok/rules/`、`.claude/rules/`、`.cursor/rules/`；这句没有单独说项目规则目录会不会递归进子文件夹。

`extra_rule_dirs` 在每个项目都加载，不受文件夹信任、仓库 `.gitignore` 和兼容开关影响，条目必须是绝对路径或以 `~/` 开头。同一内容若同时放在 `.grok/rules/` 和 `.claude/rules/`，两处都会被扫到；指南没有写按内容去重。

兼容开关在 `~/.grok/config.toml`，每格默认 `true`。Claude 的 `agents` 格管 `~/.claude/` 下的命名文件和 `<dir>/.claude/CLAUDE*.md`。关掉它之后，顶层的 `Claude.md`、`CLAUDE.md`、`CLAUDE.local.md` 仍然认。`rules` 与 `agents` 互相独立。`[compat.codex]` 的 `skills`、`rules`、`agents`、`mcps`、`hooks` 保留且当前无效，不会因此去发现 `.codex`。

## Skills

四套配置目录 `.grok/`、`.agents/`、`.claude/`、`.cursor/`，按这个顺序，在当前工作目录、其上直到仓库根的每一层、以及用户目录里查找。原句里的优先级是 “a higher-priority location overrides a lower one”。同一目录里 `skills/` 盖过同名的 `commands/`。仓库外只看当前目录和用户目录。

每个这些目录下：

- `skills/`：含 `SKILL.md` 的文件夹，包括再嵌套的文件夹。
- `commands/`：直接一层的 `*.md`，子文件夹不搜。

`[skills] paths` 里、位于仓库内的条目排在父目录之后、用户目录之前；仓库外的条目排在用户目录之后。接着是托管工作区从 skill store 同步的技能、内置技能、已启用插件。`[paths] extra_skill_dirs` 不注入技能，那是 `/import-claude` 写的；额外目录要写在 `[skills] paths`。

skill 与 command 的发现不看 `.gitignore`。已知根（`.grok/`、`.agents/`、`.claude/`、`.cursor/`）下磁盘上有的路径都会加载。要藏起来用 `[skills] ignore`。

`description` 可省略，省略时用正文第一段。可选字段包括 `when-to-use`、`user-invocable`（默认 `true`）、`disable-model-invocation`（默认 `false`）、`metadata`。自动调用同时看 `description` 和 `when-to-use`。

正文里的 `` !`command` `` 不执行，原样进模型。原句：“A `` !`git status` `` in the body runs nothing and reaches the model as literal text.” 注入正文最多 100,000 字节，与 `read_file` 的 25,000 token 上限同一套算法（4 字节算 1 token），在最后一行完整行处截断，并附一句让模型再读文件其余部分。

页内把扫描写成当前目录和它的祖先。没有写当前目录之下、尚未被读到的子目录里的 skill 会在启动时出现。嵌套说的是 `skills/` 文件夹内部还可以有更深的 skill 目录。
