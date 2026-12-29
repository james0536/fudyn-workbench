# Anatomy Skill 调研笔记

> 保存日期：2026-12-29
> 用途：评估是否用于 FUDYN 独立站产品原理讲解、短视频素材与外贸内容流水线。
> 状态：已完成资料调研，尚未在本机/云主机实际安装验证。

## 1. 一句话定位

Anatomy 是一个开源 Agent Skill（作者 Ryan，GitHub: wheresryan22/anatomy，MIT 协议）。它不画传统的方框+箭头流程图，而是把一个技术概念翻译成一台可拆解、会运动、带真实读数的等距机械装置（SVG/HTML/React），用于让客户一眼看懂机构原理。

## 2. 上游信息

- 仓库：https://github.com/wheresryan22/anatomy
- 官网：https://skills.wheresryan.sh/anatomy
- 协议：MIT
- 形态：标准 Agent Skill（根目录 SKILL.md + 脚本/示例），不是独立软件，需要支持 Agent Skills 的编码助手运行。
- 兼容工具：Claude Code、Codex、OpenCode、Antigravity、MiniMax Code 等。
- 运行依赖：Node.js 20.10+，以及 Chrome/Chromium（用于几何审计、无头截图）。React 输出档需要 React 18+；其余基本零第三方依赖。

## 3. 能完成的任务

- 把抽象原理做成有体积、有零件、有运动的等距机器，例如：
  - 缓存 key 命中跳过计算 → 弹子锁；
  - GPU 上下文服务多块画布 → 龙门绘图仪；
  - 可分离模糊 → 钉板印章 + 导轨梳子；
  - 光照随朝向变化 → 主光/补光围着转台。
- 支持交互：悬停、拆解装配体、参数变化时实时更新读数。
- 几何自检：审计穿模、悬空、法兰未落在支座、深度排序错误、线头悬空等，要求审计归零后才交付。
- 真实数字驱动：尺寸、数量、阈值、压力、流量、转速等读数与运动来自同一套模型；数字必须由用户提供或核实，不能让模型编造。
- 产出可拿走的源码：独立 HTML、裸 SVG 或 React 组件；自带 8 个示例（百分表、复古电脑、街机、测试台、液滴、火箭发动机、水波槽、3D 密码盘等）。
- 可用自带 capture.mjs 启动无头 Chromium 把页面截成 PNG，或录制动图/视频。

## 4. 不适合的任务

- 不是 CAD/工程图，也不是真实产品渲染；不能用于制造、报价、装配指导或替代 SolidWorks/CAXA。
- 不画数据图表（折线、柱状、饼图）、组织架构图、普通流程图。
- 不画人物，不画精确地图；没有明确“机构”可搭的抽象概念效果会明显变差。
- 火、烟、水、光等特效依赖 WebGL；没有 WebGL 时 SVG 仍可读，但没有着色器特效。
- 3D 模式仍为 beta；复杂模型在手机端帧率可能只有十几 FPS，上生产前需实测。
- 微信等平台不直接支持 SVG，需要转 PNG/视频。

## 5. 耗时与成本预期

官方按规模分档，且刻意追求几何正确，速度慢：

- Figure：约 40–80 个零件，通常 2–4 小时。
- Hero：约 80–150 个零件，可能数小时。
- Epic：6 小时以上，官方会建议不要开。
- 复杂 3D 完整环绕审计，30 个零件可能需要 15–20 分钟。

结论：适合少量高价值原理主图，不适合批量快速出图。

## 6. 安装与使用

### 6.1 安装（官方 skills CLI）

```bash
npx skills add wheresryan22/anatomy -g
```

交互式选择要安装到的助手；只装 Claude Code 可加参数：

```bash
npx skills add wheresryan22/anatomy -g -a claude-code
```

也可以直接克隆到对应技能目录，例如 Claude Code：

```bash
git clone https://github.com/wheresryan22/anatomy.git ~/.claude/skills/anatomy
```

### 6.2 调用

```text
/anatomy explain how a hydraulic balance valve works, interactive
```

也可以不点名技能，直接说“给我做一张能交互的等距原理讲解图”“给文档配一张解释性插图”，技能会被自动加载。

### 6.3 提高成功率的要点

- 讲清要解释的机制和真实数字（尺寸、压力、流量、速比、阈值、数量），不要只描述画面。
- 可以直接指定一个已有物件（如平衡阀、减速机、搅拌罐），并说明“什么该动、动意味着什么”。
- 明确产出形态：独立 HTML、裸 SVG 还是 React 组件；浅色还是深色。

## 7. 对 FUDYN 的潜在用途

### 7.1 优先场景

- 产品页原理科普主图：负载敏感液压、平衡阀、四驱传动、折腰转向、搅拌罐减速机、破碎锤冲击机构等。
- 询盘回复中的机制说明：客户问“怎么工作/为什么耐用”时，发可交互 HTML 或截图。
- 社媒短视频素材：把交互过程录屏，配合英文旁白和字幕，用于 YouTube、Facebook、Instagram、TikTok。
- 展会/客户资料：可交互 HTML 可嵌入独立站，也可截图做 PDF 资料。

### 7.2 落地路径建议

1. 先选一个小机构（建议从液压平衡阀或搅拌罐减速机开始），用最小 Figure 档验证效果和耗时。
2. 先整理真实参数：压力、流量、速比、功率、尺寸、材质、动作逻辑；没有核实的数字不要放进图里。
3. 产出 HTML 后，用 WordPress 自定义 HTML 块或 iframe 嵌入对应产品页；SVG 直接上传前确认主题/媒体库是否允许。
4. 用 capture.mjs 或录屏导出 PNG/MP4，用于社媒和 PDF。
5. 每个产品只做 1 张高价值原理图，不追求六个产品线一次性全做。

### 7.3 边界提醒

- 它是“概念示意机器”，不是产品的精确三维还原；不能在对外资料中声称是真实结构测绘或工程图。
- 涉及安全、承载、压力、寿命等参数时，必须以原厂图纸、铭牌、检测报告或工程师确认值为准。
- 若要做真实产品外观/结构展示，仍应使用 SolidWorks/CAXA 渲染、实拍视频或专业 3D 模型。

## 8. 待验证事项

- [ ] 在笔记本或云主机确认 Node 20.10+ 与 Chromium 环境。
- [ ] 实际安装并跑通最小示例（dial-indicator 或 test-rig）。
- [ ] 实测一张 FUDYN 机构图的真实耗时、Token/API 成本和成品质量。
- [ ] 确认 WordPress 嵌入 HTML/SVG 的方式，以及移动端帧率和加载速度。
- [ ] 确认录屏、字幕、英文旁白的短视频生产流程是否能接入现有内容工作台。
- [ ] 如需要完整离线备份，可将上游仓库 fork 到 james0536 账号或下载源码归档。

## 9. 参考来源

- https://github.com/wheresryan22/anatomy
- https://developer.aliyun.com/article/1771450
- https://www.woshipm.com/ai/6478517.html
- https://decodigo.com/2026/10/anatomy-skill-claude-code.html
- https://opentoolteam.com/wheresryan22/anatomy
