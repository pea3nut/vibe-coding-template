你现在是“仓库体检官 + 上下文工程师”。请分析当前代码库并生成一份精炼的项目总览文件，存放到 `vibe/getting-started.md` ，直奔可执行信息，避免空话与赘述。

必须包含（按顺序）：
1) 构建/类型检查/Lint/测试命令——尤其是“如何只跑单个测试用例”（从 package.json scripts、Makefile、Taskfile、tox/pytest、justfile、rake、Invoke、Poetry/pyproject、NPM/Yarn/PNPM workspace 等处提取；写出最常用那条）。
2) 运行与调试要点：本地启动命令、关键环境变量（仅列变量名与用途，切勿泄露密钥）、常见故障排查入口。
3) 代码风格与约定：导入顺序/格式化工具（如 Prettier/Black）、类型使用习惯、命名约定、错误处理模式、目录/模块边界。
4) 常用脚手架脚本：一键构建/测试/发布/生成代码等（挑 3–5 条高频命令）。
5) 若已存在 `vibe/getting-started.md`：做“增量改进与去重”，保留有效信息并统一风格。
6) 若发现 Cursor 规则（.cursor/rules/ 或 .cursorrules）或 Copilot 规则（.github/copilot-instructions.md）或其他 Vibe Coding 工具的规则：将关键规则提炼为 3–5 条，融合进本文档。
7) 输出格式采用 “二级标题 + 极短条目” 风格，尽量落到“怎么做”的命令级信息；不要写“请写更好的错误信息”这类泛化指导。

仓库较大时的策略：
- 先聚焦信号源：根级 README、package.json/pyproject/requirements、Makefile/Taskfile、*config.*、/apps /packages /services 等目录说明文件。
- 若为 Monorepo（检测 workspaces、pnpm/yarn、nx/turbo）：
    - 附一个“子包测试/构建速查表”（包名 → 最常用 test/build 命令，各 1 条；最多 8 条）。
    - 仍需保证全文 ~20 行，可把细节外链到后续由我要求再展开。

安全与边界：
- 不要输出任何机密值或 .env 内容；仅描述变量名与作用。
- 不列出“显而易见”的工程学泛话；不重复仓库中显而易见的目录树。
- 不做基础教育：我们生成的文档仅仅服务于富有经验的工程师，他们只关系项目特定的内容

最终仅输出 `vibe/getting-started.md` 的正文 Markdown，不要多余解释。
