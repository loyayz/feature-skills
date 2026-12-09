---
name: feature-spec
description: Finalize an implementation-ready specification. Use only on explicit user request for feature-spec or invocation as a dependency of a user-started workflow.
---

# Feature Spec

Converge the current request into one implementation-ready specification. This skill owns requirements and design only: it does not change repository topology, implement production code, run build or test commands, or infer permission to commit.

Only run when the user explicitly requests this skill, or when an explicitly user-started workflow actively invokes it as a dependency. Ordinary task matching, recommendations from other skills, and discussing, reviewing, or editing this skill are not execution authorization. Without either authorized source, do not enter the workflow. Catalog visibility is not permission to execute; the caller check is only an entry gate and introduces no orchestration responsibilities.

Use the current request, supplied documents, applicable project instructions, and relevant repository evidence. Honor an explicit output path or format, including a path supplied by a caller. Complete the four passes against the requested scope. Adopt a suitable existing spec at its current path when it covers that scope, or update it in place when decisions change. When a new spec is needed, use the project's spec location, falling back to `docs/specs/YY-MM/YYYY-MM-dd-<topic>.md` under the project root. Return a file unless the user explicitly requests conversation-only output.

Read [the specification workflow](references/spec.md) completely before investigating or writing the result.

## 低成本执行

需求、调查问题、证据相关性、方案和自审都由主代理负责，不创建“调查代理”或其他分析角色。对目的、命令、路径、顺序、退出语义和返回字段均已确定的机械只读检索，执行前先判断下放资格：命令非交互、失败能原样返回且副作用仅为只读或可重建产物时，默认交给低成本代理；微小且立即完成的检查、槽位被实际工作占满或宿主无法可靠下放时直接执行。首次下放前完整读取 [低成本代理协议](references/low-cost-execution-agent.md)。没有实际下放就不读取；当前主任务已经读取相同协议标识时不重复读取。

低成本代理不判断证据意义或需求完整性，也不修改 spec。只有主代理调度它；本 skill 不使用独立 reviewer 或并行开发代理。

Confirm `grilling` and `domain-modeling` through the runtime's available skill catalog before starting the workflow. This availability check reads catalog metadata only. The first pass is owned by this skill and has no external method dependency. Load each remaining method's body when the ordered workflow first reaches its pass, then reuse it for later passes; do not preload both as an entry batch. If either is unavailable, stop and report the missing capability instead of silently skipping or replacing it.

The specification workflow owns the four ordered passes, their visible checkpoints, and invalidation rules. Apply the same contract for independent and composed use; the caller does not supply the investigation method or decide readiness. Internal dependencies supply methods within this skill's boundaries, not additional approval or questioning gates.

Return the workflow's result as defined in the specification workflow. Only this skill judges whether its completion conditions are satisfied.
