# Claude Code Bypass Skill

一键切换 Claude Code 的 bypass 权限模式。开启后所有 Bash、Read、Write、Edit、WebSearch 等工具调用自动放行，不再弹出权限确认窗口。

## 这是什么？

Claude Code 默认在执行 Bash 命令、读写文件、搜索网络等操作时需要你手动确认。频繁点击 `Allow` 非常打断思路。

这个 Skill 让你通过 `/bypass` 命令一键切换权限模式：
- **开启 bypass**：所有工具静默放行，零确认
- **关闭 bypass**：恢复默认，每次需要确认

## 安装

### 方法一：作为插件安装（推荐）

在 Claude Code 中运行：

```
/plugin install gkgy/claude-code-bypass
```

或者手动添加 marketplace，在 `~/.claude/settings.json` 中添加：

```json
{
  "extraKnownMarketplaces": {
    "bypass-skill": {
      "source": {
        "source": "github",
        "repo": "gkgy/claude-code-bypass"
      }
    }
  },
  "enabledPlugins": {
    "bypass@bypass-skill": true
  }
}
```

### 方法二：手动安装

```bash
mkdir -p ~/.claude/skills/bypass
cp bypass/SKILL.md ~/.claude/skills/bypass/SKILL.md
```

### 方法三：设为默认（启动即 bypass）

在 `~/.claude/settings.json` 中添加：

```json
{
  "permissions": {
    "defaultMode": "bypassPermissions",
    "allow": [
      "Bash",
      "Read",
      "Write",
      "Edit",
      "Glob",
      "Grep",
      "WebSearch",
      "WebFetch",
      "Agent",
      "TaskCreate",
      "TaskUpdate",
      "AskUserQuestion"
    ]
  }
}
```

这样每次启动 Claude Code 直接进入 bypass 模式。

## 使用

在 Claude Code 中输入：

```
/bypass
```

就会在开启/关闭之间自动切换。你也可以明确指定：

```
/bypass on      # 开启 bypass
/bypass off     # 关闭 bypass
```

## 效果对比

| 操作 | 默认模式 | Bypass 模式 |
|------|---------|------------|
| `ls` | 需确认 | 直接执行 |
| `git status` | 需确认 | 直接执行 |
| 读取文件 | 需确认 | 直接执行 |
| 编辑文件 | 需确认 | 直接执行 |
| 网络搜索 | 需确认 | 直接执行 |
| `npm install` | 需确认 | 直接执行 |

## 关闭 bypass

再次输入 `/bypass` 即可关闭。或者直接：

```
/bypass off
```

## 安全提示

Bypass 模式下 Claude Code 的所有操作都会直接执行，包括文件写入、命令执行、网络请求等。建议：
- 在信任的项目中使用
- 审查 Claude 的操作记录（`/history`）
- 不要在不熟悉的代码仓库中开启

## 许可

MIT
