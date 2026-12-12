## 终端
`Windows Terminal + PowerShell 7`

终端设置为浅色主题（Solarized Light），通过 poweshel 配置文件调整输出字体颜色以适配浅色主题。

```powershell
# 1. PSReadLine 全量浅色适配（输入高亮、补全列表、选中与搜索）
Set-PSReadLineOption -Colors @{
    Default                = '#586e75'  # 路径与普通参数
    Command                = '#268bd2'  # 命令
    Parameter              = '#6c71c4'  # 参数
    String                 = '#2aa198'  # 字符串
    Variable               = '#859900'  # 变量
    Operator               = '#586e75'  # 运算符
    Number                 = '#d33682'  # 数字
    Member                 = '#586e75'  # 属性与方法
    Type                   = '#b58900'  # 类型
    Keyword                = '#859900'  # 关键字
    Comment                = '#93a1a1'  # 注释
    Error                  = '#dc322f'  # 语法错误
    ContinuationPrompt     = '#657b83'  # 多行续行符 >>
    Emphasis               = '#cb4b16'  # Ctrl+R 搜索匹配高亮（橙色）
    Selection              = $PSStyle.Background.FromRgb(0xeee8d5) + $PSStyle.Foreground.FromRgb(0x073642)
    InlinePrediction       = '#93a1a1'  # 行内历史补全
    ListPrediction         = '#586e75'  # F2 列表补全文字
    ListPredictionSelected = $PSStyle.Background.FromRgb(0xeee8d5) + $PSStyle.Foreground.FromRgb(0x268bd2)
    ListPredictionTooltip  = '#93a1a1'  # F2 列表补全说明
}

# 2. $PSStyle 输出样式适配（表格、警告、报错、进度条）
$PSStyle.Formatting.TableHeader  = $PSStyle.Bold + $PSStyle.Foreground.FromRgb(0x586e75)
$PSStyle.Formatting.FormatAccent = $PSStyle.Foreground.FromRgb(0x268bd2)
$PSStyle.Formatting.Warning      = $PSStyle.Foreground.FromRgb(0xb58900) # 暗金色替代亮黄
$PSStyle.Formatting.Verbose      = $PSStyle.Foreground.FromRgb(0x2aa198) # 青色替代亮黄
$PSStyle.Formatting.Debug        = $PSStyle.Foreground.FromRgb(0xcb4b16) # 橙色替代亮黄
$PSStyle.Formatting.Error        = $PSStyle.Foreground.FromRgb(0xdc322f)
$PSStyle.Formatting.ErrorAccent  = $PSStyle.Foreground.FromRgb(0x268bd2)
$PSStyle.Progress.Style          = $PSStyle.Foreground.FromRgb(0xb58900) # 进度条改暗金色

# 3. ls 文件与目录样式适配
$PSStyle.FileInfo.Directory      = $PSStyle.Bold + $PSStyle.Foreground.FromRgb(0x268bd2)
$PSStyle.FileInfo.SymbolicLink   = $PSStyle.Foreground.FromRgb(0x2aa198)
$PSStyle.FileInfo.Executable     = $PSStyle.Foreground.FromRgb(0x859900)

```

```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

# ========== theme ==========
if ($env:TERM -ne 'dumb') {
    $theme = Join-Path $PSScriptRoot 'profile.theme.ps1'
    if (Test-Path $theme) { . $theme }
}

# ========== functions ==========

function agyy { agy --dangerously-skip-permissions @args }

function bash { & 'C:\Program Files\Git\bin\bash.exe' @args }

# starship
if (Get-Command starship -ErrorAction SilentlyContinue) {
    Invoke-Expression (&starship init powershell)
}

```

### powershell
如果安装了 msix 版本的 powershell（也就是最新版的 powersehll），由于 msix 的沙箱机制会导致使用 powershell 异常，解决方案是：安装 msi 版本的 powersehll7

```powershell
winget uninstall --id Microsoft.PowerShell
winget install --id Microsoft.PowerShell --source winget --version 7.6.10.0 --installer-type wix
Get-Command pwsh # 确认 Source 指向 C:\Program Files\PowerShell\7\pwsh.exe
```

### herdr
> <!-- 这是一个链接，标题为：https://github.com/herdrdev/herdr -->
[https://github.com/herdrdev/herdr](https://github.com/herdrdev/herdr)
>

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/26696583/1796460448911-8f71a86b-ff7a-46d1-99f3-d80cf4f42def.png)

工作区结构（项目列表、对应目录和分屏布局）是保存在硬盘里的，不管是执行 `herdr server stop` 还是电脑关机重启，都不会被清空。

```powershell
irm https://herdr.dev/install.ps1 | iex
```

`~\AppData\Roaming\herdr\config.toml`

```toml
onboarding = false

[theme]
name = "solarized-light"
auto_switch = false

[terminal]
# 新建工作区/窗格时的默认目录：
# "follow" 继承当前工作区目录；也可以直接改成你的项目根目录，如 "~/Desktop/Project"
# new_cwd = "follow"

[keys]
# 保留原有 Ctrl+b 前缀的同时，增加免前缀的 Ctrl+Alt 组合键
goto = ["prefix+g", "ctrl+alt+g"]
new_workspace = ["prefix+shift+n", "ctrl+alt+n"]
switch_workspace = ["prefix+shift+1..9", "ctrl+alt+1..9"]
focus_agent = "prefix+alt+1..9"

# Tab 切换与全屏缩放
previous_tab = ["prefix+p", "ctrl+alt+["]
next_tab = ["prefix+n", "ctrl+alt+]"]
new_tab = ["prefix+c", "ctrl+alt+c"]
zoom = ["prefix+z", "ctrl+alt+z"]

# 按 Ctrl+b 再按 t，弹出一个临时 PowerShell 7 浮窗（用完 exit 即关闭）
[[keys.command]]
key = "prefix+t"
type = "popup"
command = "pwsh.exe -NoLogo"
description = "open scratch pwsh"
width = "80%"
height = "80%"

```

## agy cli
### statusline.ps1
```powershell
# PowerShell 7+ Antigravity CLI (agy) Statusline (2-Line, Adaptive)
[Console]::InputEncoding  = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$ErrorActionPreference = 'SilentlyContinue'

$raw = [Console]::In.ReadToEnd()
if ([string]::IsNullOrWhiteSpace($raw)) { exit 0 }

$data = $raw | ConvertFrom-Json

# 终端宽度判断（< 80 列自动进入窄屏精简模式）
$width    = [int]($data.terminal_width ?? 120)
$isNarrow = $width -lt 80

# ANSI 颜色
$reset   = "`e[0m"
$dim     = "`e[2m"
$cyan    = "`e[36m"
$green   = "`e[32m"
$yellow  = "`e[33m"
$red     = "`e[31m"
$magenta = "`e[35m"
$blue    = "`e[34m"

# 辅助函数：兼容数组或数值类型的计数提取
function Get-SafeCount($val) {
    if ($null -eq $val) { return 0 }
    if ($val -is [System.Array]) { return $val.Count }
    if ($val -is [int] -or $val -is [long] -or $val -is [double]) { return [int]$val }
    if ($null -ne $val.active)  { return [int]$val.active }
    if ($null -ne $val.running) { return [int]$val.running }
    return 0
}

# ================= 第一行：状态 / 目录与Git / 模型 / 上下文 / 计数 =================
$line1 = [System.Collections.Generic.List[string]]::new()

# 1. Agent 状态徽章
$state = ($data.agent_state ?? 'idle').ToString().ToLower()
$badge = switch -Wildcard ($state) {
    'idle'      { $isNarrow ? "${green}●$reset" : "${green}● READY$reset" }
    'ready'     { $isNarrow ? "${green}●$reset" : "${green}● READY$reset" }
    'thinking*' { $isNarrow ? "${magenta}◆$reset" : "${magenta}◆ THINKING$reset" }
    'working*'  { $isNarrow ? "${yellow}⚙$reset" : "${yellow}⚙ WORKING$reset" }
    'running*'  { $isNarrow ? "${yellow}⚙$reset" : "${yellow}⚙ WORKING$reset" }
    'tool*'     { $isNarrow ? "${cyan}▸$reset" : "${cyan}▸ TOOL$reset" }
    default     { "${magenta}$($state.ToUpper())$reset" }
}
$line1.Add($badge)

# 2. 工作目录 + Git 分支与脏状态 (*)
$cwd = $data.workspace.current_dir ?? $data.cwd ?? (Get-Location).Path
if ($cwd) {
    $dirName = Split-Path $cwd -Leaf
    $branch  = $data.vcs.branch ?? (git -C $cwd rev-parse --abbrev-ref HEAD 2>$null)

    $isDirty = $false
    if ($null -ne $data.vcs.dirty) {
        $isDirty = [bool]$data.vcs.dirty
    } elseif ($branch) {
        $isDirty = [bool](git -C $cwd status --porcelain --untracked-files=no 2>$null)
    }

    if ($branch) {
        $bStr = $isDirty ? "${red}$branch${yellow}*$reset" : "${dim}$branch$reset"
        $loc  = $isNarrow ? $bStr : "$cyan$dirName$reset ($bStr)"
    } else {
        $loc  = "$cyan$dirName$reset"
    }
    $line1.Add($loc)
}

# 3. 当前模型
$model = $data.model.display_name ?? $data.model.id ?? "agy"
$line1.Add("$blue$model$reset")

# 4. 上下文窗口占用（窄屏隐藏进度条）
$pctRaw = $data.context_window.used_percentage
if ($null -ne $pctRaw) {
    $pct = [math]::Clamp([math]::Round([double]$pctRaw), 0, 100)
    $ctxColor = $pct -ge 90 ? $red : ($pct -ge 70 ? $yellow : $green)
    if ($isNarrow) {
        $line1.Add("ctx $ctxColor$pct%$reset")
    } else {
        $filled = [math]::Round($pct / 12.5)
        $bar = ('█' * $filled) + ('░' * (8 - $filled))
        $line1.Add("ctx $ctxColor$bar $pct%$reset")
    }
}

# 5. 按需显示运行计数（仅 > 0 时出现）
$artCount = Get-SafeCount ($data.artifact_count ?? $data.artifacts)
$subCount = Get-SafeCount ($data.subagents)
$tskCount = Get-SafeCount ($data.task_count ?? $data.tasks ?? $data.background_tasks)

$counters = [System.Collections.Generic.List[string]]::new()
if ($artCount -gt 0) { $counters.Add("${cyan}art:$artCount$reset") }
if ($subCount -gt 0) { $counters.Add("${magenta}sub:$subCount$reset") }
if ($tskCount -gt 0) { $counters.Add("${yellow}tsk:$tskCount$reset") }
if ($counters.Count -gt 0) {
    $line1.Add($counters -join " ")
}

# 6. 沙盒标记 & 会话花费（仅生效时显示）
if ($data.sandbox.enabled -eq $true) {
    $line1.Add("${yellow}sandbox$reset")
}
$cost = [double]($data.cost.total_usd ?? 0)
if ($cost -gt 0) {
    $line1.Add(("{0}`${1:N4}{2}" -f $dim, $cost, $reset))
}

# ================= 第二行：Gemini & 3P 双配额 =================
function Format-QuotaGroup($label, $q5h, $qWk, $compact) {
    $parts = [System.Collections.Generic.List[string]]::new()

    if ($null -ne $q5h.remaining_fraction) {
        $p5 = [math]::Round([double]$q5h.remaining_fraction * 100)
        $c5 = $p5 -le 15 ? $red : ($p5 -le 35 ? $yellow : $green)
        $resetStr = ""
        if (-not $compact -and $q5h.reset_in_seconds -gt 0) {
            $ts = [TimeSpan]::FromSeconds([double]$q5h.reset_in_seconds)
            $resetStr = $ts.TotalHours -ge 1 ? " $dim($([math]::Floor($ts.TotalHours))h$($ts.Minutes)m)$reset" : " $dim($($ts.Minutes)m)$reset"
        }
        $parts.Add("5h:$c5$p5%$reset$resetStr")
    }

    if ($null -ne $qWk.remaining_fraction) {
        $pw = [math]::Round([double]$qWk.remaining_fraction * 100)
        $cw = $pw -le 15 ? $red : ($pw -le 35 ? $yellow : $green)
        $parts.Add("wk:$cw$pw%$reset")
    }

    if ($parts.Count -gt 0) {
        return "$dim$label$reset " + ($parts -join " ")
    }
    return $null
}

$line2 = [System.Collections.Generic.List[string]]::new()
if ($data.quota) {
    $gLabel = $isNarrow ? "Gem" : "Gemini"
    $gStr   = Format-QuotaGroup $gLabel $data.quota.'gemini-5h' $data.quota.'gemini-weekly' $isNarrow
    $tpStr  = Format-QuotaGroup "3P"    $data.quota.'3p-5h'     $data.quota.'3p-weekly'     $isNarrow
    if ($gStr)  { $line2.Add($gStr) }
    if ($tpStr) { $line2.Add($tpStr) }
}

# 输出
$output = [System.Collections.Generic.List[string]]::new()
$output.Add($line1 -join " $dim|$reset ")
if ($line2.Count -gt 0) {
    $output.Add($line2 -join " $dim|$reset ")
}

Write-Output ($output -join "`n")

```

### settings.json
```json
{
  "colorScheme": "solarized light",
  "statusLine": {
    "type": "command",
    "command": "pwsh -NoProfile -NonInteractive -ExecutionPolicy Bypass -File C:\\Users\\ywy\\.gemini\\antigravity-cli\\statusline.ps1",
    "enabled": true
  },
}

```

### plugins
+ grill-me 全家桶：<!-- 这是一个链接，标题为：https://github.com/mattpocock/skills -->
[https://github.com/mattpocock/skills](https://github.com/mattpocock/skills)
+ baoyu-skills：<!-- 这是一个链接，标题为：https://github.com/JimLiu/baoyu-skills -->
[https://github.com/JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills)
+ tw93/Waza：<!-- 这是一个链接，标题为：https://github.com/tw93/Waza -->
[https://github.com/tw93/Waza](https://github.com/tw93/Waza)

### cli+mcp+skills
+ gh
+ context7
+ rtk-ai/rtk
+ oraios/serena ??
+ citrolabs/ego-lite
+ colbymchenry/codegraph

### ego-lite
agy 会跳过 `Windows 目录联接（Junction）`，需要配置以下内容，才能正确加载 ego-browers

```json
{
  "entries": [
    {
      "path": "C:\\Users\\ywy\\.local\\share\\ego\\active_version_dir\\ego-skills"
    }
  ]
}

```

