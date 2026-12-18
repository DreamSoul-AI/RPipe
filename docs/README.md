# 研发文档导航

RPipe 是可直接修改的研究流水线模板。先从[项目首页](../README.md)了解用途和最小使用流程，研发协作从[AGENTS.md](../AGENTS.md)及[REPO.md](../REPO.md)进入。

## 当前文档

开发与研究按文档职责分别维护。每个目录保存对应正文，开发计划和研究计划独立；两份设计各保留一份完整正文。

| 文档 | 回答的问题 |
| --- | --- |
| [使用指南](<使用指南 Usage Guide 研究流水线.md>) | 怎样配置、运行和修改模板？ |
| [通用调研](<研究流水线 通用调研 General Search.md>) | 工程问题、机制、方案和依据是什么？ |
| [文献调研](<研究流水线 文献调研 Literature Search.md>) | 前人研究、证据和研究缺口是什么？ |
| [代码架构设计](<代码架构设计 Code Architecture Design 研究流水线.md>) | 职责、能力、结构、流程和质量目标如何组织？ |
| [代码结构设计](<代码结构设计 Code Structure Design 研究流水线.md>) | 架构如何映射到目录、模块、接口和依赖？ |
| [开发计划](<开发计划 Development Plan 研究流水线.md>) | 接下来实现什么、为何做、怎样验收？ |
| [研究计划](<研究计划 Research Plan 研究流水线.md>) | 要回答什么研究问题，怎样设计实验并判读？ |
| [缺陷记录](<缺陷记录 Bug Report 研究流水线.md>) | 当前有哪些待处理、处理中或待验证的问题？ |

## 历史记录

- [开发记录](<记录 Records/开发记录 Development Record>)：代码与文档调整、设计决定及缺陷关闭经过。
- [运行记录](<记录 Records/运行记录 Run Record>)：实际执行的环境、版本、命令、结果和未覆盖范围。

历史名称、旧路径、提交和运行身份按原事实保留；其中指向当前正文的仓内链接随迁移更新。已有记录不因目录调整成为当前候选的新验证。

## 开发入口与经验归档

[包与命令配置](../pyproject.toml) · [CLI与流程入口](../src/rpipe/__main__.py) · [Study目录](../studies) · [测试说明](../tests/README.md) · [统一测试入口](../tests/run.py) · [CPU工作流](../.github/workflows/unit-tests.yml)

此前经验已从队列清理：[CI按影响检查与证据复用](https://github.com/DreamSoul-AI/RPipe/blob/18809718388ed76f22ae40788ddd4dc74fb2bf80/docs/%E7%BB%8F%E9%AA%8C%20Learnings/workspace.md)及[早期经验](https://github.com/DreamSoul-AI/RPipe/blob/2241cb0f0020160cbdf96a7d761da72c1693ba3d/docs/%E7%BB%8F%E9%AA%8C%20Learnings/Experience.md)从固定历史版本追溯。


## 当前文档与记录入口

当前设计、计划、使用说明及各课题调研在本目录直接维护。按日记录归入 `记录 Records/`，分别沿开发、运行和研究记录定位。

- [代码架构设计 Code Architecture Design 研究流水线](<代码架构设计 Code Architecture Design 研究流水线.md>)
- [代码结构设计 Code Structure Design 研究流水线](<代码结构设计 Code Structure Design 研究流水线.md>)
- [使用指南 Usage Guide 研究流水线](<使用指南 Usage Guide 研究流水线.md>)
- [开发计划 Development Plan 研究流水线](<开发计划 Development Plan 研究流水线.md>)
- [研究流水线 文献调研 Literature Search](<研究流水线 文献调研 Literature Search.md>)
- [研究流水线 通用调研 General Search](<研究流水线 通用调研 General Search.md>)
- [研究计划 Research Plan 研究流水线](<研究计划 Research Plan 研究流水线.md>)
- [缺陷记录 Bug Report 研究流水线](<缺陷记录 Bug Report 研究流水线.md>)
- [开发记录 Development Record](<记录 Records/开发记录 Development Record/>)
- [运行记录 Run Record](<记录 Records/运行记录 Run Record/>)
