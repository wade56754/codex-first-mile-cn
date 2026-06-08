# AGENTS 安全模板

把这一段加入项目的 AGENTS.md，防止 Codex 把敏感信息写进仓库。

## 绝对禁止

- 不保存 API key。
- 不保存 token。
- 不保存 cookie。
- 不保存密码。
- 不保存 auth header。
- 不保存私信原文、客户隐私、付款信息。
- 不把本机环境变量输出到聊天或日志。
- 不把真实凭证写入测试 fixture。

## 示例值规则

- 示例密钥只能写成 `YOUR_API_KEY`。
- 示例 token 只能写成 `YOUR_TOKEN`。
- 示例密码只能写成 `YOUR_PASSWORD`。
- 示例 cookie 只能写成 `YOUR_COOKIE`。
- 不要编造看起来像真实凭证的假值。

## 外部平台规则

- 不绕过验证码。
- 不绕过登录安全检查。
- 不自动处理平台风控弹窗。
- 不做无人确认的真实发布、删除、付款、群发。

## 提交前检查

```bash
rg -n "api[_-]?key|token|cookie|password|authorization|bearer|sk-" .
```

命中后逐条确认：只能是安全说明或占位符，不能是真实凭证。

