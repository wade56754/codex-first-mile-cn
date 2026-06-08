# Codex 任务总结样例

完成一次任务后，可以要求 Codex 按这个格式总结。

```md
## 任务目标

- 修复 settings 页面保存成功后没有提示的问题。

## 改动文件

- `src/pages/settings.tsx`
- `src/components/Toast.tsx`

## 实现说明

- 保存成功后调用现有 toast helper。
- 没有新增依赖。
- 没有修改鉴权逻辑。

## 验证

- `pnpm test settings`
- 手动打开 `/settings`，修改昵称并点击保存。

## 失败尝试

- 第一次定位到按钮事件，但发现真正问题是保存成功后没有触发反馈状态。

## 剩余风险

- 当前只验证了成功路径，失败路径仍需单独补测试。

## 下次建议

- 给保存失败状态补一个测试。
- 把 toast 使用规则写入项目 AGENTS.md。
```

