# 来源与适配

正文取自 Lauren Tan 的 [pstack](https://github.com/cursor/plugins/tree/af458a9b16b38f5777f6961c27cd628910380dfa/pstack)，使用原项目 MIT 许可。下列相对路径以该版本的 pstack 目录为基准。各入口采用中文简述，正文保留英文，去除 Cursor 专属调用字段并统一排版。

## 本地技能

- software-engineering 合并 skills 下的 principle-foundational-thinking, principle-experience-first, principle-redesign-from-first-principles, principle-subtract-before-you-add, principle-minimize-reader-load, principle-outcome-oriented-execution, principle-fix-root-causes, principle-make-operations-idempotent。各节开头采用原 description 中的适用条件。
- performance-research 使用 skills/principle-explain-the-number 和 skills/benchmark-checklist。持续实验参考 skills/poteto-mode/playbooks/hillclimb.md，优化顺序取自同目录的 perf-issue.md。实验按当前环境选择测量工具，撤回范围限定为本轮改动，提交遵循用户授权。
- explain-code 整合 skills/how、skills/teach 和 skills/why，编辑清单取自 skills/unslop。将 Cursor 子任务改为当前会话只读分析，讲解跟随用户语言。
- problem-framing 采用 skills/reframe 正文。
- engineering-corrections 采用 skills/correct。按请求区分评估与实施，提交及指令文件变更遵循任务授权，用列表记录规则与执行机制。

## 上游技能的本地补丁

补丁使用零行上下文。在补丁对应的上游基线副本中用 git apply --unidiff-zero 重建本地版本。更新时将上游基线、本地版本和新版进行三方合并。

- patches/typescript-best-practices.patch 基于 skills/typescript-best-practices，将 skills/principle-type-system-discipline 和 skills/principle-boundary-discipline 作为本地参考。示例保留上游代码。
- patches/shuorenhua.patch 为本机 shuorenhua 增加按需引用的 skills/technical-writing 和 skills/unslop。英文规则用于英文文本，格式遵循所在项目的要求。补丁以技能目录为根，保留原技能已有的文本编辑边界。
