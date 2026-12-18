# 2026-12-11 Workspace同步与文档目录验证

[研发文档导航](../../README.md)

## 来源与执行范围

本次基线为dev的[ef247d9](https://github.com/DreamSoul-AI/RPipe/commit/ef247d90d6e640ee28f902ea81736375ca1bd01f)，Workspace来源固定为[3a016a8](https://github.com/DreamSoul-AI/workspace/tree/3a016a802c1a63fe382caeff18edf7c6c8ddf47f)。执行为Windows／Python3.13.9，显式使用已有解释器及`-S`标准库模式，未安装或升级依赖，输出保存于源码树外。

## 验证入口

使用既有`tests/impact.py --base origin/dev --execute --results-root <external-root>`核对按影响选择、文件引用与编码。临时核验脚本另核八份现行正文（七份迁移，使用指南保持独立Markdown）、历史内容保全、相对路径、GitHub标题及显式锚点、同步后规则的项目保留差异。脚本及原始JSON留在外部任务目录，不新增产品脚本或无意义测试。

## 结果

**本地文档检查通过**。既有选择器判为docs范围，exit_code=0，document_errors=[]；因根README参与包描述，package_required=true，打包未在本轮执行。

临时静态核验确认八份现行正文（七份迁移，使用指南保持独立Markdown）除路径重算、当前架构标题及旧标题锚点外完整保留；原有62份日期记录除仓内链接外内容不变。全部仓内Markdown的710处本地引用及对应章节、显式锚点检查无错误，迁移前同口径711处也无错误。差异检查通过；文件UTF-8可读，无替换字符。

研发共用正文与固定正式模板逐项核对，仅保留项目标题与入口、RPipe宿主源码例外、经验保全补充三项已声明差异；空白USER模板与来源一致。目录中没有旧“计划／设计／开发”分类页，没有新建空壳正文；所有改动均为Markdown，业务、测试实现和Actions配置未改。

## 未执行范围

本地阶段未运行浏览器逐页渲染、CPU工程回归、GPU研究实验，也未本地构建wheel／sdist。根README参与包描述，既有选择器要求打包另行验证；本轮不把链接检查冒充打包安装验收。用户已授权后续提交、推送并经PR合入dev，交付需核候选自身必需检查；远端CI与本地结果分开核对，历史SHA的工程和科学结果保留原身份。main和版本发布不在范围。
