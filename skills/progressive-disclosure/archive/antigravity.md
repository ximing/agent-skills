# Antigravity

快照日期：2026-11-25。

来源：

- https://antigravity.google/docs/rules
- https://antigravity.google/docs/skills
- https://antigravity.google/docs/customization-discovery

App、CLI、IDE 扩展、IDE 都在这些页面的适用范围内。CLI 另有两处只属于 CLI 的 skill 目录，见下。

## 指令文件

`AGENTS.md` 和 `GEMINI.md` 不使用 frontmatter，全文始终生效（`always_on`）。两者都存在时都加载，规则是累加，不互相替换。原句：“Rules are cumulative rather than replacement-based”。

工作区目录以及其上直到仓库根的每一层都会读。每一层包括：

- `<dir>/AGENTS.md`、`<dir>/GEMINI.md`
- `<dir>/.agents/AGENTS.md`、`<dir>/.agents/GEMINI.md`
- `<dir>/.agents/rules/*.md`，以及旧的 `<dir>/.agent/rules/*.md`

工作区是：App 里加进项目的每个文件夹；CLI 里启动 `agy` 的文件夹，加上 `--add-dir` 或 `/add-dir` 加进去的文件夹。不在仓库里时只查工作区文件夹自己。工作区之下的子文件夹不搜，即使正在读或改那里的文件。原句：“if you open the repository root, Antigravity doesn’t load `src/routes/AGENTS.md`, even when the agent reads files in that folder.”

全局、无 frontmatter、始终生效的还有 `~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md`。模块化全局规则在 `~/.gemini/config/rules/*.md`，这些需要 frontmatter。

也认旧目录名 `.agent/`、`_agents/`、`_agent/`。新项目用 `.agents/`。

## `.agents/rules/`

`rules/` 里的每个 `.md` 必须有 frontmatter，且 `trigger` 只能是 `always_on`、`model_decision`、`glob`、`manual`。缺 frontmatter，或 `trigger` 无法识别（页面举例：驼峰 `alwaysOn`、`modelDecision`），文件被静默丢掉。

| trigger | 行为 |
| --- | --- |
| `always_on` | 每回合注入全文。不需要 frontmatter 时，页面建议直接写进 `AGENTS.md` |
| `model_decision` | 先只注入路径和 `description`，任务匹配时再读全文。`description` 必填 |
| `glob` | 与匹配文件交互时激活。要有 `globs` 或 `glob`。以 `*` 开头的模式加引号，避免 YAML 把 `*` 当成别名锚 |
| `manual` | 只在 `@` 提及时加入。CLI 不支持规则提及 |

扫描只到 `rules/` 的直接子级。`.agents/rules/frontend/react.md` 这种更深的文件被忽略，除非写进 `.agents/rules.json` 的 `include_only` 或 `entries`。`rules.json` 点名的规则保留自己的 frontmatter，`trigger` 仍然生效。`skills.json`、`agents.json`、`plugins.json` 是同一类清单，清单是在标准目录之外追加，不替换标准目录。

`@[label](path)` 在体积检查之前把目标文件正文内联进来；目标若有 frontmatter，只拼 Markdown 正文。相对路径相对规则文件所在目录，`~/` 会展开成用户主目录。单独的 `@filename` 不内联，只改写成工作区内的规范绝对路径。清单里的 `path` 不展开 `~`。

单个规则文件在展开 `@[label](path)` 之后超过 24,000 字节会截断。全体全局规则和 `always_on` 规则共享约 20,000 token；超出时最大的那些文件从内联正文降成 `- <path>: <description>`。这个预算和插件、skills、MCP 的定制预算分开。

每回合开始前会重读 rules 和 skills，下一句话即可用到新文件，不必重启。CLI 的 `/skills` 列表要 `/skills reload` 或新开对话才更新。

同名 skill 或自定义 agent 只留一个，优先级是：仓库里由 `.gemini/config.json` 的 `personal_customization_dir` 指向的个人目录，然后工作区（含其 `.agents/` 清单），然后 `~/.gemini/config/`，然后内置。规则不按这个顺序互相替换，找到的规则都加载。插件 skill 的名字是 `<plugin>:<skill>`。

## Skills

默认目录 `.agents/skills/<name>/SKILL.md`，仍兼容 `.agent/skills`。工作区以及其上直到仓库根的每一层都读。`skills/` 只扫直接子级；更深的要写进 `skills.json`。

每一回合先看到可用 skill 的 name 和 description，判断相关后再读完整 `SKILL.md`。`name` 可选，缺省用文件夹名。`description` 必填，页面要求用第三人称并带上能对上任务的关键词。

位置：

| 表面 | 位置 |
| --- | --- |
| App | `<workspace>/.agents/skills/<folder>/`，以及祖先直到仓库根；全局 `~/.gemini/config/skills/<folder>/` |
| CLI | 同上，另加 `~/.gemini/config/plugins/<plugin>/skills/`。还从 `~/.gemini/antigravity-cli/skills/` 和 `~/.gemini/skills/` 加载，这两处 App 不读，且优先级高于上面的全部位置，清单里的 `exclude` 也藏不住它们 |
| IDE | 工作区 `.agents/skills/` 与 `~/.gemini/config/skills/`；旧的 `~/.gemini/antigravity/skills/` 也认 |

CLI 会把 skill 转成同名斜杠命令。App 里可以自动调用，也可以输入 `/<skill-name>`。

个人目录若落在仓库里面（`personal_customization_dir`，`{user}` 换成 `USER`，Windows 上是 `USERNAME`），那里的定制优先于项目自己的 `.agents/`。
