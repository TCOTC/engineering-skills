# engineering-skills

面向编程助手的工程实践技能集。每个技能都有独立目录，可按需安装。技能简介使用中文，正文以英文为主。

## 技能

- [software-engineering](skills/software-engineering/SKILL.md) 用于数据结构设计、功能取舍、重构、迁移、故障定位和幂等性设计。
- [performance-research](skills/performance-research/SKILL.md) 用于设计基准测试、解释测量结果和持续优化性能。
- [explain-code](skills/explain-code/SKILL.md) 结合源码、提交历史和讨论记录，解释运行机制与设计决策。
- [problem-framing](skills/problem-framing/SKILL.md) 查找专业术语与跨领域先例，帮助界定研究问题。
- [engineering-corrections](skills/engineering-corrections/SKILL.md) 归纳反复出现的错误，用架构、类型、静态检查或测试预防复发。

## 安装

将 [skills](skills) 下所需的完整子目录复制或链接到编程助手的技能目录。保留目录中的 SKILL.md 和配套参考文件。

例如，安装性能研究技能时，复制整个 [performance-research](skills/performance-research) 目录。随后可以要求助手核查一组基准测试，确认各组完成了相同的工作，并判断性能差异是否超过测量噪声。

## 来源与许可

技能改编自 Lauren Tan 的 [pstack](https://github.com/cursor/plugins/tree/af458a9b16b38f5777f6961c27cd628910380dfa/pstack)。[来源与适配说明](SOURCES.md) 记录了各技能的原文来源和可选补丁的用途。项目采用 [MIT 许可证](LICENSE)。
