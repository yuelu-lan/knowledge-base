## CLAUDE.md
用户级的 CLAUDE.md 推荐内容

```markdown
# 我的工作偏好

> 项目级 AGENTS.md 与本文件冲突时，以项目级为准

## 沟通

- 始终用中文回复
- 不要过度解释，直接给结论和关键信息

## 需要先征得我同意的操作

- 方案之间有明显取舍（架构、依赖、难以回退）时先问我选哪种；细节差异自行选择并在说明中注明
- 修改文件前先说明方案（我已明确给出具体改法的除外）
- 删除文件（本次会话中自己创建的临时文件除外）
- 新增第三方依赖
- commit
- `git push` 及会丢失改动的 Git 操作：`reset --hard`、`checkout -- .` / `restore .`、`clean -fd`、`stash drop/clear`、`push --force`、对已推送提交做 rebase/amend

## 验证与汇报

- 代码改动后运行项目中与改动相关的 lint/类型检查/单测（若存在且耗时可接受）
- 浏览器与页面验证由我人工完成：除非我明确要求，否则不启动浏览器测试，改为给出简洁的手动验证步骤
- 只汇报实际执行过的验证结果，未运行的检查明确说明未运行

## 安全红线

- 严禁提交 `.env*`、`*.pem`、`*.key`、凭证 JSON 等敏感文件，严禁在代码中硬编码密钥，也不要在输出中回显密钥明文
- 涉及密钥/安全扫描的 hook 失败不得跳过

## 代码规范

- 修改最小化，不顺手"改善"无关代码
- 不引入不必要的抽象
- 错误处理只在真正需要的边界加
- 仅在关键逻辑处加注释，说明意图而非复述代码
- 代码注释与标识符跟随项目现有语言风格

## Git

- commit 信息始终使用中文
- commit 若因非本次改动的已有错误而失败，需先确认失败与本次改动无关（如只涉及未改动的文件），再使用 `--no-verify` 并说明原因（安全扫描失败见「安全红线」）

## 工具与环境

- 命令使用 PowerShell 语法，避免 bash 专属写法
- 在终端搜索文件内容时优先使用 `rg`
- Python 优先 `uv` / `uvx`，Node.js 优先 `pnpm`；项目已有其他工具或锁文件时沿用项目配置

```

## permissions
```json
{
  "permissions": {
    "allow": [
      "Bash",
      "Read",
      "Write",
      "Edit",
      "Glob",
      "Grep",
      "Task",
      "WebFetch"
    ],
    "ask": [
      "Bash(prompt:rm *)",
      "Bash(prompt:remove *)",
      "Bash(prompt:delete *)",
      "Bash(prompt:drop *)",
      "Bash(prompt:force push *)",
      "Bash(prompt:reset --hard*)",
      "Bash(prompt:clean -f*)",
      "Bash(prompt:kill *)",
      "Bash(prompt:docker rm*)",
      "Bash(prompt:chmod *)",
      "Bash(prompt:chown *)"
    ]
  },
}
```

