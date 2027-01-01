# SolidWorks Automation Skill 审查存档

> 状态：仅调研存档，暂不下载、不安装、不接入生产流程。
> 存档日期：2027-01-01。

## 1. 来源

- 上游仓库：https://github.com/wzyn20051216/solidworks-automation-skill
- 公开资料显示许可证：MIT（仍需以仓库 LICENSE 和源码为准）。
- 类型：SolidWorks 自动化 Agent Skill + MCP Server + CLI/Python API + CAD Studio。

## 2. 初步定位

该项目不是单纯的“图片/二维图纸一键生成可制造三维模型”工具，而是让 Codex、Claude、Cursor 等 Agent 通过 SolidWorks COM/API、MCP 工具和脚本，对本地 SolidWorks 进行参数化建模、装配、工程图、导出、审查和恢复。

它更适合：

- 参数明确的简单零件、标准件、孔槽、阵列、倒角、圆角；
- 已有 SolidWorks 模板或参数表的重复改型；
- 装配、工程图、BOM、PDF/STEP/STL/DXF 等导出；
- 生成预览图、审查报告、执行日志和失败回滚。

它不能替代机械工程师对复杂结构、公差、强度、工艺、装配干涉、钣金展开、焊接、模具、仿真和制造可行性的审核。

## 3. 环境要求（公开资料）

- Windows 10/11；
- 原生 SLDPRT/SLDASM/SLDDRW 操作需要已安装并授权的 SolidWorks；
- 公开资料以 SolidWorks 2026 为主要验收目标，也提到 2024；具体兼容版本以仓库 capabilities.yaml、README 和真机测试为准；
- Python 3.10+；
- 原生 CAD 自动化可能需要 pywin32、comtypes；
- MCP 调用可能需要 mcp、pydantic；
- PDF 回读审查可能需要 PyMuPDF；
- 网格模型处理可能需要 trimesh、pygltflib、numpy、Pillow；
- 无 SolidWorks 时，可能通过 OCCT 等后端生成 STEP/STL/GLB 等开放格式，但不能生成原生 SolidWorks 文件。

## 4. 能力边界

公开资料将能力分为 verified、stable、pilot、blocked 等状态。

相对成熟或优先验证的方向：

- 零件建模；
- 螺纹孔、孔槽、倒角、阵列；
- 装配与配合；
- 工程图和导出；
- STEP/STL/IGES/PDF/DXF/DWG 等开放格式；
- 预览、尺寸回读、审查报告和执行追踪。

仍需人工复核或试点的方向：

- 齿轮、运动研究、FEA、模具、钣金、焊件等；
- 复杂二维图纸理解；
- 非标工程机械结构；
- 承重、液压、安全件和出口客户确认件。

工具返回成功不等于模型正确；必须检查实体、尺寸、特征树、工程图、导出文件和实际制造要求。

## 5. 与自媒体/外贸 3D 工作台的区别

### 5.1 SolidWorks Automation Skill

- 目标：工程设计、参数化建模、CAD 自动化、工程图和制造交付。
- 输入：结构化参数、规格书、已有 CAD 模板、可被理解的图纸信息。
- 输出：原生 SLDPRT/SLDASM/SLDDRW、STEP、STL、PDF、DXF 等。
- 运行环境：Windows + 本地 SolidWorks，强依赖 CAD 软件和授权。
- 价值：减少重复建模、改型、出图、导出和检查工作。

### 5.2 自媒体/外贸展示 3D 工作台

- 目标：产品展示、短视频、独立站、客户询盘、社媒矩阵和数字人内容。
- 典型技术：Three.js/WebGL、GLB/GLTF、模型压缩、材质灯光、相机运动、热点标注、产品参数、动画和网页嵌入。
- 输入：已完成的 CAD 模型、扫描模型、渲染模型或简化网格。
- 输出：网页 3D 展厅、旋转/拆解/爆炸动画、短视频、产品详情页素材。
- 价值：让海外客户快速理解产品外观、结构、配置和应用场景。

Three.js 本身是浏览器 3D 渲染和交互框架，不是 CAD 建模器；它不能直接生成可制造的 SolidWorks 原生特征。

## 6. 两者如何相互辅助

推荐形成“工程模型 → 展示资产 → 外贸内容”的链路：

1. SolidWorks/CAXA 完成产品设计、参数和工程图；
2. SolidWorks Automation Skill 可辅助批量改型、生成零件/装配/工程图、导出 STEP/STL/GLB；
3. 对展示模型进行轻量化、减面、压缩、材质和动画处理；
4. 自媒体工作台或独立站用 Three.js 加载 GLB/GLTF，实现旋转、拆解、爆炸、热点、参数弹窗和询盘入口；
5. 短视频/数字人工作台调用渲染图、动画、产品参数和英文卖点；
6. 客户询盘后，再把需求回传到 CAD/参数化设计和报价流程。

### 以越野叉车 X35 为试点

- 工程侧：先整理 X35 的尺寸、载荷、门架、轮胎、液压、发动机、配重、属具等参数；
- CAD 侧：只对已有模板或简单可参数化部件做自动化，不直接让 AI 凭空生成整机；
- 展示侧：导出轻量化 GLB，制作整车旋转、门架升降、货叉动作、四驱/越野场景等展示；
- 外贸侧：把 3D 展示嵌入独立站产品页，连接 WhatsApp、询盘表单和英文参数表；
- 审核侧：工程人员确认尺寸、结构、安全和出口资料，社媒内容不得把未验证动画表述为真实功能。

## 7. 安装前安全审查清单

在正式安装前，需要逐文件审查：

- LICENSE、README、SKILL.md、capabilities.yaml；
- install.js、setup.py、MCP 注册脚本、依赖清单；
- 是否修改环境变量、MCP 配置、系统 PATH、注册表或启动项；
- 是否联网下载脚本、模型、依赖或更新；
- 是否会覆盖现有 SolidWorks 文件、模板、工程图或备份；
- 是否有日志、回滚、权限隔离和失败恢复；
- 是否支持当前 SolidWorks 版本、Windows 版本和 Agent 客户端；
- 是否有真实真机测试、Issue 修复记录和可复现案例。

## 8. 当前决策

- 暂不安装、不下载、不接入生产 Agent。
- 先作为“CAD 自动化候选工具”存档。
- 后续如确认试用，应先在非生产 Windows 环境或虚拟机中测试简单零件，并与人工建模结果对比。
- 自媒体 3D 工作台继续独立迭代；SolidWorks Automation Skill 只作为上游工程资产生产和导出工具，不替代 Three.js 展示层。

## 9. 最终操作结论

**SolidWorks Automation Skill 与自媒体 3D 工作台不是二选一，而是上下游配合关系。**

- **SolidWorks Automation Skill 是生产端**：负责把参数、图纸、模板和工程需求转化为 CAD 模型、工程图、BOM 与可导出文件；适合重复改型、标准件、孔槽、装配和出图等规则明确的工作。
- **Three.js/自媒体 3D 工作台是展示端**：负责把已经确认的模型轻量化、动画化，并嵌入独立站、短视频、社媒和询盘流程；不承担可制造 CAD 建模、公差计算、工程图生成和制造审核。
- **推荐主链路**：`参数/图纸/已有模板 → SolidWorks 或 CAXA 工程设计 → SolidWorks Automation Skill 辅助改型与导出 → STEP/STL/GLB 轻量化 → Three.js 网页展示与动画 → 独立站/社媒/短视频/询盘转化 → 客户需求回流 CAD 与报价`。
- **X35 试点原则**：先整理真实参数和已有模型，只自动化规则明确的部件；整机结构、安全件、液压、承重、公差、工艺和出口资料必须由工程人员复核。未经验证的动画不得宣传为真实功能。
- **后续启用条件**：完成源码、依赖、MCP 配置、文件覆盖、联网行为、回滚机制和 SolidWorks 版本兼容性审查；先在非生产环境测试简单零件，再决定是否接入正式外贸工作台。

## 10. 参考来源

- https://github.com/wzyn20051216/solidworks-automation-skill
- https://agentindex.app/en/tool/wzyn20051216-solidworks-automation-skill/
- https://skillsllm.com/skill/solidworks-automation-skill
- https://blog.csdn.net/2301_80635989/article/details/166114744
- https://threejsresources.com/industries/manufacturing
