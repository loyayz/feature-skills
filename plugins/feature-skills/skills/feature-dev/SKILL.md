---
name: feature-dev
description: Implement a finalized specification and validate affected scope. Use only on explicit user request for feature-dev or invocation as a dependency of a user-started workflow.
---

# Feature Dev

Implement an implementation-ready specification in the current task. This skill owns code changes, implementation self-check, ordinary test decisions, affected-scope validation, and the implementation commit. Do not run tests by default; run them only when the user explicitly requests test execution.

Only run when the user explicitly requests this skill, or when an explicitly user-started workflow actively invokes it as a dependency. Ordinary task matching, recommendations from other skills, and discussing, reviewing, or editing this skill are not execution authorization. Without either authorized source, do not enter the workflow. Catalog visibility is not permission to execute; the caller check is only an entry gate and introduces no orchestration responsibilities.

Require a finalized implementation-ready specification or an equivalently precise current requirement. If a missing decision would change business behavior, authorization, an external contract, or the minimum production design, stop and report the exact requirement gap instead of inventing it.

Read [the development workflow](references/development.md) completely before modifying files.

## 实现方式

优先遵守用户明确指定的执行方式或上限。默认由主代理完成实现。按验收依赖拆分：子任务能基于已有契约独立实现并核对业务结果时，才交给开发代理。若一方需要另一方本轮定义的请求类型、查询结果或状态转换才能验收，由主代理贯通这条调用链。命令已确定的机械检索和验证按下述低成本执行规则下放。

## 低成本执行

实现策略、技术映射、批次、普通测试选择和验证范围由本 skill 的主代理负责。对范围与命令已经确定的机械构建、测试、静态检查和只读核对，执行前先判断下放资格：命令非交互、失败能原样返回且副作用仅为只读或可重建产物时，默认交给低成本代理；微小且立即完成的检查、槽位被实际工作占满或宿主无法可靠下放时直接执行。首次下放前完整读取 [低成本代理协议](references/low-cost-execution-agent.md)。没有实际下放就不读取；当前主任务已经读取相同协议标识时不重复读取。

只有主代理调度低成本代理。并行开发代理不得派生低成本代理，也不能把自己的实现责任转交给低成本代理。
