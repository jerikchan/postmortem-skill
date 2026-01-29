---
id: PM-XXX
title: [简短描述问题]
severity: medium
created: YYYY-MM-DD
updated: YYYY-MM-DD
related_commits: []
tags: []
---

# PM-XXX: [简短描述问题]

## 问题概述

[一句话描述发生了什么问题]

## 影响范围

- **受影响的功能/模块:** [列出受影响的部分]
- **影响的用户范围:** [所有用户/特定场景用户/内部用户]
- **持续时间:** [从发现到修复的时间]

## 根本原因

[详细分析为什么会发生这个问题]

### 代码层面
[具体的代码问题，比如逻辑错误、边界情况未处理等]

### 设计层面（可选）
[如果有设计缺陷，在此描述]

### 流程层面（可选）
[如果有流程问题，比如缺少测试、code review 疏漏等]

## 触发条件

> **关键！** 这部分用于 `/postmortem check` 时匹配代码变更

### 文件路径模式
```
src/path/to/affected/files/**
```

### 代码模式
```typescript
// 描述会触发此问题的代码模式
// 例如：异步操作没有正确处理错误
async function someFunction() {
  const result = await riskyOperation(); // 没有 try-catch
}
```

### 操作序列
1. [步骤1]
2. [步骤2]
3. [问题出现]

## 修复方案

### 修复代码

```diff
- // 原始问题代码
- const result = await riskyOperation();
+ // 修复后的代码
+ try {
+   const result = await riskyOperation();
+ } catch (error) {
+   handleError(error);
+ }
```

### 相关 Commits
- [`abc1234`](link) - 修复描述

## 预防措施

- [ ] **Code Review 检查点:** [Review 时应该检查什么]
- [ ] **测试用例补充:** [需要添加什么测试]
- [ ] **文档更新:** [是否需要更新开发文档]
- [ ] **架构改进:** [是否需要架构层面的改进]

## 经验教训

[从这次事件中学到的可推广的经验，用于指导未来的开发]

1. [经验1]
2. [经验2]

---

*最后更新: YYYY-MM-DD by [Author]*
