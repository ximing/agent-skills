# Claude Code

快照日期：2026-11-25。

来源：

- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/skills

直接读取 `AGENTS.md` 的版本线是 v2.1.277 起。下面的条款按这两页当时的正文记录。

## 指令文件

`CLAUDE.md` 和 `CLAUDE.local.md` 从当前工作目录以及其上每一层加载，启动时拼接，从文件系统根往下排，更近的在后。同一层里 `CLAUDE.local.md` 接在 `CLAUDE.md` 后面。当前目录之下的 `CLAUDE.md` / `CLAUDE.local.md` 不在启动时加载；Claude 在那个子目录里 Read、Write、Edit 另一个文件，或用算作读取的 Bash（例如对单个文件 `cat`、`head`）时，加载一次。

`@path` 在加载时展开，相对路径相对写有 import 的那个文件，最深 4 跳。反引号和代码块里的路径不展开。原句：“writing `` `@README` `` keeps the text literal, while `@README` outside backticks imports the file.” 块级 HTML 注释在注入前剥掉，代码块里的保留。

建议每份 `CLAUDE.md` 少于 200 行。启动时加载的文件超过 4 MiB 整份跳过。按需加载的文件另有字符上限：子目录 `CLAUDE.md` / `CLAUDE.local.md` 及其 `@path`、子目录 `.claude/rules/`、带 `paths` 的规则。200K 上下文窗口是 40,000 字符；1M 窗口在 Opus 4.6 / Sonnet 4.6 上是 200,000，其后的模型是 150,000。超限时只给开头，并附一句让 Claude 用 Read 读剩下的部分。这个上限在 v2.1.309 之前不加到按需文件上。页面把该上限写在这些按需文件上，没有写到 `AGENTS.md`。

## AGENTS.md

默认在工作目录及其祖先都没有 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md` 时，才直接读 `AGENTS.md`。用户目录 `~/.claude/CLAUDE.md`、组织托管的 `CLAUDE.md`、`.claude/rules/` 不参与这道拦截，会和 `AGENTS.md` 一起留在上下文里。

条件满足时：

- 启动加载工作目录及其祖先里的每一份 `AGENTS.md` 和 `.claude/AGENTS.md`。交互会话里有类似 `no CLAUDE.md found; AGENTS.md loaded: …` 的一行。
- 子目录的 `AGENTS.md`：Claude 用 Read 打开那里的文件，且该子目录自己没有上述三种 CLAUDE.md 文件时加载。页面这句话写的是 Read。
- 每份 `AGENTS.md` 里的 `@path` 会展开，`claudeMdExcludes` 同样适用。
- 不读 `AGENTS.local.md`、`AGENTS.override.md`，也不读 `.agents/` 目录下的内容。原句：“Not read: `AGENTS.local.md`, `AGENTS.override.md`, or anything under a `.agents/` directory”。

因为 `CLAUDE.local.md` 算拦截文件，一份被 gitignore 的 `CLAUDE.local.md` 也会让默认模式停掉原生 `AGENTS.md`。要两者都读，把 Project instructions 设为 `claude-md-and-agents-md`。

Project instructions 四个值：

| 值 | 读什么 |
| --- | --- |
| `claude-md-or-agents-md` | 默认。有 CLAUDE.md 家族就读那些；都没有才读 AGENTS.md |
| `claude-md-and-agents-md` | 两者都读。同一目录先 CLAUDE.md 再 AGENTS.md。已经由 import 或 symlink 载入的 AGENTS.md 不读第二次 |
| `claude-md` | 只读 CLAUDE.md |
| `managed-only` | 启动时只留组织托管 CLAUDE.md 和 auto memory。子目录 CLAUDE.md、子目录 rules、带 paths 的规则仍按需加载 |

设置可写在 `pluginConfigs` 下，插件 ID 是 `cc-plugin-agents-md@builtin`，键为 `options.instructionFiles`。只从用户 settings、`--settings` 或托管 settings 读，项目和 local settings 里的同名项被忽略。v2.1.285 之前的 ID 是 `agents-md@builtin`；v2.1.285 起两个 ID 都认。

这些会话读不到原生 `AGENTS.md`，Project instructions 也不会出现在 `/config` 里：版本早于 v2.1.277；用 `/plugin` 关掉了读取 AGENTS.md 的内置插件；从 v2.1.276 或更早升级后的第一次会话（下一会话起可读）。v2.1.281 之前，部分会话（页面举例：Amazon Bedrock、关掉遥测）只读 CLAUDE.md。这些情况下页面建议用 `CLAUDE.md` 里的 `@AGENTS.md` 引进来。

只含 `@AGENTS.md` 的 `CLAUDE.md` 不会把根文件读两次。用散文写“去读 AGENTS.md”时，Claude 只有在决定打开那个文件时才看得到。symlink 到 `AGENTS.md` 时内容读一次；Edit / Write 拒绝写穿 symlink。Windows 上 Git 在未开 `core.symlinks` 时会把提交进去的 symlink 检出成普通文本。

经 Project instructions 读入的 `AGENTS.md` 和 `CLAUDE.md` 还有三处差别：`InstructionsLoaded` hook 不触发（import 或 symlink 进来的会触发）；`--add-dir` 且设置了 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` 时，附加目录的 CLAUDE.md 会加载，它的 AGENTS.md 不加载；工作区外的 `@path` 只在该项目已经批准过外部 import 时加载，不再弹批准框。

## `.claude/rules/`

`.claude/rules/` 下的 `.md` 递归发现。没有 `paths` 的规则在启动时加载，优先级与 `.claude/CLAUDE.md` 相同。有 `paths` 的规则在 Claude 对匹配文件使用 Read、Write、Edit，或算作读取的 Bash（单文件 `cat`、`head`）时加载。模式相对包含该 `.claude` 的目录；用户级 `~/.claude/rules/` 相对会话的主工作目录。

`paths` 是规则 frontmatter 里唯一被读取的字段，其他字段忽略且不报错。YAML 解析失败时当作没有 `paths`，整份当启动规则加载。花括号展开的整份 `paths` 共享 1,000 条展开结果和 4 MiB 的预算，超预算的模式按未展开的字面量使用，因此匹配不到文件。

## Skills

项目 skill 在 `.claude/skills/<name>/SKILL.md`。启动时加载当前目录及其祖先直到仓库根的 `.claude/skills/`。当前目录之下的要等 Claude 第一次读或改那个子目录里的文件，之后本会话一直可用；在那之前不出现在 `/` 菜单里。同目录名的根 skill 和嵌套 skill 都保留：`/name` 是根上那份，`/apps/web:name` 是嵌套那份。优先级：企业高于个人，个人高于项目。个人 `~/.claude/skills` 不进入 Cowork 和云会话。

先看到 name 和 description，决定使用时再读正文。description 省略时用正文第一段非空行。技能列表里 description 加 `when_to_use` 截到 1,536 字符。不认识的 frontmatter 字段忽略且不报错；认识的字段会生效，其中包括 `paths`、`disable-model-invocation`、`context`。`paths` 用和规则一样的 glob，相对 Claude 的当前工作目录。打包上传到 claude.ai、Skills API、`package_skill.py` 只接受规范字段 `name`、`description`、`license`、`compatibility`、`metadata`、`allowed-tools`，多出来的键直接报错。

`` !`command` `` 会执行。`${CLAUDE_SKILL_DIR}` 替换成所加载那份 `SKILL.md` 所在目录。页面建议 `SKILL.md` 少于 500 行，长材料放到同目录的其他文件，由正文点名后再读。

这次打开的 skills 页把项目位置写成 `.claude/skills/`。页内没有写会扫描 `.agents/skills/`。

## 本机观察

下面不是官网条款。2026-11-25 在本机 Claude Code 2.1.331 上用临时目录核对过，目录随后删除。

- 只有 `AGENTS.md` 时，回复里出现了文件中的记号。
- 同目录同时有 `CLAUDE.md` 和 `AGENTS.md` 时，回复里只有 `CLAUDE.md` 的记号。
- Git 仓库根有 `AGENTS.md`、`pkg/AGENTS.md` 另有记号、`pkg/note.txt` 没有记号。不使用工具的提问只报出根记号。随后一次只 Read `pkg/note.txt` 的会话，在这次 Read 之后把 `pkg/AGENTS.md` 附进了上下文，回复同时报出根记号和子目录记号。本机插件钩子挂在 Read 上。子目录自带 CLAUDE.md、以及 Write / Edit 会不会挂上子目录 `AGENTS.md`，这次没有实跑。
