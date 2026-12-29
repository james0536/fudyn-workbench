# Machine Skill 调研笔记

> 保存日期：2026-12-29
> 用途：评估用于 FUDYN 重型机械产品的 3D 剖切、运行演示、独立站嵌入和短视频生产。
> 状态：已完成资料调研，尚未在本机或云主机实际安装、生成和录屏验证。

## 1. 一句话定位

Machine Skill 是开源 Agent Skill，仓库为 `AirsupHQ/machine-skill`，MIT 协议。用户用一句话描述机器，Agent 先检索真实设备资料，再生成一个可交互的单文件 HTML 3D 仿真页面；支持剖切、爆炸图、X 光、参数调节、故障演示和确定性录屏。

## 2. 上游信息

- GitHub：https://github.com/AirsupHQ/machine-skill
- 介绍资料：https://www.aiezz.com/en/tutorial/tutorial-e226b418f30374398ada6828
- 仓库聚合页：https://heatdrop.ai/repo/AirsupHQ/machine-skill
- 形态：标准 Agent Skill，可用于 Claude Code 或其他支持 Agent Skills 的宿主。
- 输出：独立 HTML 文件，运行时内联，Three.js 固定版本 0.170 通过 CDN 引入。
- 录屏依赖：Node.js 18+、Playwright、Chromium、ffmpeg。
- 浏览器要求：支持 WebGL 2 的桌面版 Chrome、Edge、Firefox 或 Safari；复杂模型建议使用带独立 GPU 的电脑。

## 3. 核心能力

### 3.1 机械建模与展示

- 使用程序化 Three.js 几何构建机器，包含真实比例、命名零件、实体部件、叶片、齿轮、螺栓、管道、壳体等。
- 材质可表现金属、钛合金、铜、塑料等；支持灯光、阴影、环境光遮蔽、Bloom、热辉光和展示环境。
- 支持拖拽视角、暂停、慢动作、实时标签、爆炸视图、X 光视图、半剖/四分之一剖和带实体截面的剖切。
- 剖切使用闭合实体和裁剪平面，可生成具有加工表面和剖面线的实体截面，不依赖额外封盖网格。

### 3.2 物理与参数

- 内置小型物理/工程模型，包括 Brayton 循环、火箭喷管、泵曲线、扭转振动、Darcy 渗流、Kienzle 切削模型等。
- 转速、阀门开度、流量、扬程、NPSH、温度、振动等数值由对应模型计算，而不是单纯播放预设动画。
- 可设置故障条件并演示失效，例如超速、阀门浮动、部件断裂或刚性碎片等。

### 3.3 视频与截图

- `scripts/record.mjs` 可逐帧推进仿真，生成可重复的 MP4、静帧或指定帧图片。
- 支持 1080×1350 等竖版尺寸、超采样、运动模糊、帧率、背景音乐和本地音频。
- `pinkscan.mjs` 可检查视频中是否出现异常纯品红帧，用于自动化渲染质检。
- 页面可通过 `?film=1&shot=main` 等参数进入确定性电影模式，录屏时只在脚本推进时更新时间。

## 4. 安装与调用

### 4.1 推荐安装

```bash
npx skills add AirsupHQ/machine-skill -g -a claude-code
```

全局安装位置通常为：

```text
~/.claude/skills/machine
```

只安装到当前项目：

```bash
npx skills add AirsupHQ/machine-skill
```

### 4.2 直接克隆

```bash
git clone https://github.com/AirsupHQ/machine-skill.git ~/.claude/skills/machine
```

### 4.3 录屏依赖

```bash
npm i -D playwright
npx playwright install chromium
```

ffmpeg 需要按操作系统包管理器安装。

### 4.4 调用示例

```text
/machine a hydraulic gear pump, cut open, show gear meshing and oil flow
```

其他可参考的提示词：

```text
/machine a hydroelectric Francis turbine
/machine a Swiss lever escapement, slowed down so I can see the impulse
/machine the gearbox of a 5 MW wind turbine, cut open
/machine a steam locomotive valve gear, and give me a 30 second video for X
```

### 4.5 提示词要点

1. 写清真实机器名称、型号或标准，例如 API 610 OH2 离心泵、越野叉车四驱桥、液压齿轮泵。
2. 明确哪些部件运动、运动方向、速度范围、阀门或负载如何变化。
3. 明确输出用途：独立站嵌入、短视频、截图、展会大屏或 PDF 资料。
4. 视频用途要说明时长、画幅和字幕语言；社媒竖版通常使用 9:16 或 4:5。
5. 提供真实尺寸、功率、压力、流量、转速、速比、材质和工况；没有核实的数据应标记为示意值。

## 5. 限制与风险

- 几何是程序化生成的示意模型，追求比例和零件数量，不保证制造公差、CAD 精度、装配干涉或真实加工工艺。
- 物理模型是透明的小型教学模型，不是 CFD、FEA、疲劳寿命、噪声、振动或认证工程分析；页面应说明简化假设。
- 复杂页面可能包含约 60 万三角面，阴影、AO、Bloom 同时开启时对显卡要求较高；手机端可能卡顿。
- 不适合人物、风景、地图、数据图表或纯流程图；这些场景应使用其他工具。
- 生成结果依赖模型对真实设备的检索和理解，关键结构、标准、参数和安全表述必须由工程师复核。
- 若用于产品宣传，不得把示意剖切、简化物理或故障动画表述为真实检测、认证、性能保证或制造依据。
- 视频中的音乐、素材、字体和第三方依赖需要确认授权；商业发布前保留来源和许可记录。

## 6. 与 anatomy 的选型对比

| 维度 | machine-skill | anatomy |
| --- | --- | --- |
| 视觉形式 | 写实 3D、Three.js、物理仿真、材质和光照 | 等距 SVG/HTML，可选 WebGL 特效 |
| 核心强项 | 重型设备剖切、爆炸图、参数调节、故障演示、确定性录屏 | 抽象原理隐喻、精细零件、静态或轻交互插图、几何审计 |
| 工程可信度 | 比例和结构接近真实，但仍是程序化示意 | 视觉几何严谨，但不是工程模型 |
| 运行性能 | 复杂模型可能需要独立 GPU，手机端压力较大 | 通常更轻，浏览器兼容性更好 |
| 视频生产 | 内置逐帧录屏、竖版尺寸、运动模糊、音乐和坏帧检查 | 可截图或自行录屏，没有同等完整的电影模式 |
| 适合内容 | 产品内部结构、运行演示、展会大屏、短视频 | 技术文章、产品页原理主图、说明书插图、概念科普 |
| 嵌入方式 | 单文件 HTML，可 iframe 或自定义 HTML 块嵌入 | 独立 HTML、SVG 或 React 组件 |

建议组合使用：

- 产品页首屏或短视频：优先评估 machine-skill 的 3D 剖切和运行演示。
- 技术文章、FAQ、说明书和静态原理插图：优先使用 anatomy。
- 两者都不能替代真实 CAD、SolidWorks 渲染、实拍视频、检测报告和工程师确认。

## 7. 对 FUDYN 的优先应用方向

### 7.1 高价值候选设备

1. 液压齿轮泵、柱塞泵、多路阀、平衡阀、油缸和马达组成的液压系统。
2. 越野叉车四驱桥、差速器、传动轴、转向机构和制动系统。
3. 搅拌罐上装的减速机、液压马达、搅拌叶片、卸料机构和液压回路。
4. 两头忙的挖掘臂、回转机构、铲斗、连杆和液压阀。
5. 破碎锤的活塞、钎杆、蓄能器、换向阀和冲击过程。
6. 伸缩臂叉装车的伸缩臂、变幅油缸、稳定支腿和载荷曲线。

### 7.2 建议试点顺序

1. 先选一个结构相对明确、参数容易核实的机构，例如液压齿轮泵或破碎锤内部冲击机构。
2. 收集真实资料：外形尺寸、功率、压力、流量、转速、速比、材质、接口、标准和已有的 CAD/照片。
3. 用最小可验证版本生成 HTML，先检查结构、剖切、运动方向和参数是否合理。
4. 由机械工程师或熟悉产品的人员复核，标注“示意模型/教学演示”，避免客户误认为认证仿真。
5. 用录屏脚本输出 9:16 或 4:5 短视频，再制作英文旁白、字幕、WhatsApp 询盘入口和产品页 CTA。
6. 独立站嵌入前测试桌面端、手机端、加载速度、WebGL 兼容性和 WordPress 缓存。
7. 若效果稳定，再扩展到六个产品线；不要一次性生成全部整机。

### 7.3 与独立站和内容工作台的衔接

- 产品页：嵌入可交互 HTML，放在“工作原理”或“内部结构”模块。
- 询盘页：在对应产品的 Quote 表单旁放演示视频或截图，提高客户提问质量。
- 社媒：输出 15–30 秒竖版视频，配英文标题、字幕和 WhatsApp 链接。
- 邮件跟进：把截图、短 GIF 或视频链接放入客户回复，解释结构和维护点。
- 资料包：将静态截图和 PDF 说明放入产品资料，注意 SVG/HTML 与 PDF 的版权和清晰度。

## 8. 待验证事项

- [ ] 确认本机或云主机 Node、Playwright、Chromium、ffmpeg 环境。
- [ ] 实际安装 machine-skill，并运行仓库自带示例。
- [ ] 测试生成一个 FUDYN 机构的真实耗时、Token 成本、文件大小和帧率。
- [ ] 验证 WordPress 自定义 HTML/iframe 嵌入、移动端 WebGL 和缓存策略。
- [ ] 验证录屏、字幕、英文配音、音乐授权和短视频导出流程。
- [ ] 由工程师核对结构、运动方向、压力流量和安全表述。
- [ ] 评估是否需要把上游仓库 fork 到 james0536 账号或保存源码归档。

## 9. 参考来源

- https://github.com/AirsupHQ/machine-skill
- https://www.aiezz.com/en/tutorial/tutorial-e226b418f30374398ada6828
- https://heatdrop.ai/repo/AirsupHQ/machine-skill
- https://agent-skills.cc/skills/wheresryan22-anatomy
