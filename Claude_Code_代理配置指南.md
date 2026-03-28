# Claude Code 国内代理配置指南（Win11 + Clash）

## 问题背景

Claude Code 在中国大陆无法直接访问，即使网页版正常，命令行和 VSCode 插件也会报 **403 错误**。原因是 Claude Code 不会自动读取系统代理，需要单独配置。

---

## 解决方案

### 核心配置文件

**路径：** `C:\用户\<你的用户名>\.claude\settings.json`

在该文件中添加 `env` 字段：

```json
{
  "effortLevel": "high",
  "env": {
    "HTTPS_PROXY": "http://127.0.0.1:7890",
    "HTTP_PROXY": "http://127.0.0.1:7890"
  }
}
```

> ⚠️ 端口号根据你的代理软件实际端口修改，Clash for Windows 默认是 `7890`

---

## 常见代理软件端口

| 软件 | 默认 HTTP 端口 |
|------|--------------|
| Clash for Windows | 7890 |
| ClashX (Mac) | 7890 |
| Clash Verge | 7890 |
| V2Ray / Xray | 10809 或 1080 |
| Surge | 6152 |

> 查看实际端口：打开 Clash → 常规 → 端口

---

## 操作步骤

1. 打开文件夹 `C:\用户\<你的用户名>\.claude\`
2. 用记事本打开 **`settings.json`**（注意不是 `setting.json` 也不是 `settings.local.json`）
3. 按上方格式添加 `env` 字段并保存
4. **完全退出 VSCode** 后重新打开
5. 打开 Claude Code 面板，登录成功 ✅

---

## 注意事项

- Claude Code 的代理配置与 VSCode 的 `settings.json` **完全独立**，两个是不同文件
- 修改后必须**完全退出重启 VSCode**，不能只关窗口
- 登录过程中出现 "Build something great / You're all set up" 页面说明**登录已成功**，是正常现象
- 如果换了代理节点或端口变了，回来改这个文件就行

---

## 快速验证

在 VSCode 终端运行，确认环境变量生效：

```powershell
echo $env:HTTPS_PROXY
# 应输出：http://127.0.0.1:7890
```
