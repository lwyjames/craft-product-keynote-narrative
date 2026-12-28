---
name: craft-product-keynote-narrative
description: 叙事与文案。将自有产品的零散卖点提炼为 L1 发布叙事框架，规划章节顺序与页面拆并，展开为 L2 逐页叙事，完成标题、上屏短句、讲解词、演示重点、过渡与时间校准。常规交付止于 L2，支持单独脑暴、系列审校、复盘、改稿和按需提取审阅或讲解词视图。正式项目沿用同一主稿，需要时由内容统筹提供文档支持。Use for product keynote storytelling, launch narrative, Chinese speaker notes and timing.
---

# 叙事与文案

Shape a story an audience can follow once, while the presenter speaks and the product demo runs. Preserve what the product actually does. Use the user's currently approved product brief, UX flow, and project decisions; never silently resurrect an abandoned feature or a superseded asset.

## Establish the assignment

1. Identify audience, announcement purpose, allocated slides/time, stage of work, approved source materials, prohibited claims, and the immediate deliverable. Treat launch requirements as user-provided inputs, including requirements already supplied in the conversation or project. Organize them without inventing requirements on the user's behalf. Label any suggested defaults as proposals or assumptions, not confirmed requirements; ask only when a missing choice would materially change the claim or demo. Search project context when an earlier decision is relevant, then prioritize the latest approved material.
2. Distinguish a verified product capability from a proposed idea, a launch promise, and an inference. Keep the distinction visible in the working notes. Do not invent integration, availability, performance, privacy, or compatibility claims.
3. Respect the requested stage. If the user says to discuss direction without images/slides, deliver text only. If the user asks for a single page, build one focused page; do not expand it into an unsolicited deck. For multiple pages, identify the audience takeaway and what the audience should be able to see or understand on each page. Leave layout and media selection open unless requested.
4. Honor the latest source restrictions, approved wording, exclusions, audience, product naming, and asset version. Project-specific details are not global defaults.

## 自有产品发布会的默认范围

- 当前常规交付到 L2 逐页发布叙事。只要方向、标题、单页、估时或 L1 时，交到用户所需深度。主稿已确认、用户说“继续”、给了 UX 或提到 Keynote，均不单独构成扩展到分镜或整场统筹的委托。已有明确的后续要求照常履行。
- 写清观众能看到什么变化、演示如何证明。只在需要时提出视觉建议，说明依据。单项文案不自动扩展为整场视觉设计或制作管理。
- 友商发布会的拆解和分析报告沿用「友商洞察」的原流程，不套用本节 L2 范围。课程和其他项目保留各自的已约定流程。

## 一份主文档，按需使用文档支持

- 先区分独立文案与项目工作。仅讨论方向、脑暴标题、独立单页、改一句话或单独估时，按请求轻量回复。用户指定只要文字、只读评估时不改文件。用户要求创建或修订正式发布叙事时，实际创建或更新并交付唯一的 `<文档标题>.md`，不得止于对话提纲。使用项目标题，不加阶段、版本和审批后缀，尊重指定文件名。
- 延续项目先读取同一主文档的当前内容、文件身份、项目 ID 和版本。主标题确需更改时沿用原文件身份及历史。已有 Storyboard 或后期工程时在原稿对应位置续作，不重建早期副本。旧叙事、旧 Storyboard 并存时先核对用户指定正本与历史批准，冲突只问相关项，未经授权不得覆盖、删除或整体迁移。
- 叙事端负责主线、章节、页面拆并和排序建议、上屏文案、讲解词、演示证明与时间预算。「内容统筹」(`presentation-storyboard-governance`) 仅在需要时提供主稿结构、稳定页面 ID、版本与确认范围、只读视图等后台支持。两端共用一次编辑和一次保存，避免相互递归或各自维护一套文案。
- 结构化主稿需要配套的 `presentation-storyboard-governance`。先确认该组件含 `references/launch-master.md`，且其校验器支持 `--scope` 和 `--view`。已有 `storyboard_manifest` 仍按原格式续作。仅有旧校验器或无可用组件时，继续完成文字、时间预算和原稿内必要的修订，明确标注结构尚未核验，不新建第二份正本，不把旧格式强制改为 v2。

## 按交付范围使用同一份主稿

1. **L1 发布叙事框架**。从已有需求和产品、UX 依据整理目标、受众、明确的范围、预算和限制，区分用户确认、提议、假设及待核实项。形成叙事主线、价值层级、章节和功能顺序。仅确定框架时不强求逐页讲稿、编号或视觉方案。不得要求用户重复提交已有需求或让其另写需求文档。
2. **L2 逐页发布叙事**。在同一份 MD 里展开已明确的页面，逐页写标题、核心表达、必要的上屏文字、讲解词、演示重点、时长与转场。正文标题即采用的标题。沿用或由统筹端分配稳定语义 ID，避免在框架内再抄逐页内容。只展开已具备条件的章节，其他章节可保留在框架。需求足够时可直接起草 L2，无需逐级审批。
3. **另行委托的单项工作**。用户明确要单页设计、参考页探索或独立素材时，直接交相应专业流程，保留指定范围与专业自检。无须先补整章分镜或登记全套工程。仅需分镜时，在原页按请求整理对应方案，保留未知项，未确认的视觉建议标待审。分镜请求不等于正式投产。
4. **按需接续 L3/L4**。明确要求制作管理、跨环节验收或多格式一致性核对时，按指定范围使用内容统筹。既有分镜、工程和在途任务依原约定接续。回改讲稿时保留未受影响的页面 ID、视觉意图、素材引用、锁定及批准，检查衔接、演示证据和时序，只标记确受影响的引用。不降级已有页面，不擅自改动其他工程。
5. **确认与修订**。成熟度和确认状态分开，按文档、章节或页面实际范围记录草稿、待确认、已确认、需复验。只有明确批准当前版本及范围才记已确认，保留确认依据。认可方向不自动批准讲稿或画面。受影响的内容修订递增版本并保留旧确认作历史。未改页面沿用其有效依据，不反复请用户批准。仅制作进度更新不重开不变的文案。
6. **校验与交付**。具备配套统筹时，正式更新前核实源文件和授权范围。在副本中执行 `scripts/validate_storyboard_manifest.py` 的结构检查，成功后再对获授权的同一主稿保存。L1/L2 普通保存无需分镜字段和制作批准。缺少运行能力时说明未检查，保留可交付的文案，不宣称批准或已核验。
7. **多个派生视图**。常规按需提取领导审阅版、讲解词版。仅明确需要时提取已有分镜或制作管理视图。缺少分镜或成果时说明现状，不为只读导出补造内容。按统筹端 `--view leadership|speech|storyboard|production` 提取或对已有老稿按范围只读整理。只交所需视图，标明来源、修订和范围。视图反馈回到主文档修改后重生成，不在视图上另存一套内容。讲稿保留讲者提示和时间依据，不把内部引用、验证记录或生产参数混入口播。

## Find the story

1. State the concrete situation the audience recognizes, the friction it causes, the product's distinct intervention, the visible proof, and the benefit after use. Avoid invented statistics, melodramatic scenes, and generic claims such as “more intelligent and convenient.”
2. Choose a message hierarchy: whole-section promise → pillar or feature promise → page takeaway → supporting facts. A feature's name, tagline, pain-point headline, and slide title have different jobs; do not force the same phrase into all four.
3. Choose the grouping principle that best clarifies value: user persona, journey, work mode, or problem family. Avoid making the user wade through an inventory of unrelated capabilities. If an established hierarchy exists, revise within it unless the user asks to restructure.
4. Identify one hero moment that can be shown or clearly described. Compare before/after only where the difference is accurate and meaningful. Make the demo action prove the headline. Explain why the experience belongs at the system level only when that claim is supported.
5. When collaborating with external hardware or apps, explain the user-visible handoff and ownership clearly; do not replace a benefit with architecture jargon.

## Choose keynote headlines

撰写、对比或审校中文标题时，先读[标题文案创作规范](references/keynote-headlines.md)。示例只演示编辑方法。复盘和校准优先采用用户本次提供并允许使用的材料。不要沿用示例里的产品承诺。

First decide what viewers need to remember, what the demo proves, and what the presenter can explain. Read sibling titles together. Prefer a matched rhythm for a series; preserve exact UX names and accurate scope even when this breaks symmetry. Keep stage copy and social taglines distinct.

## Write each page or beat

Use a compact working map: **audience takeaway | slide headline | on-screen words | demo/visual beat | spoken note | duration**. Include only requested columns in the final answer, but maintain alignment between them. A pain-point page should establish the tension without prematurely presenting the full solution. A reveal page should show the change plainly. A proof page should let the UX or demo carry the claim.

- Keep on-screen copy sparse and legible in one glance. Use natural simplified Chinese unless the user requests another language. Treat proposed taglines as options until one is approved.
- Write speaker notes to be spoken aloud: conversational, warm, concrete, and paced for the image or demo. Do not read the screen verbatim or recite an implementation spec. Use the names approved for this project. Replace jargon with user outcomes; retain technical terms only when the audience needs them.
- Give a visual or illustration brief only when requested. Specify subject, action, eyeline, device orientation, focal point, unused space for text, and continuity with approved UX. For every person-and-device scene, explicitly rank the audience's visual evidence priority as `person`, `screen`, or `balanced`; do not leave the camera viewpoint to image generation.
- When the screen provides the product proof, make it the primary focal point. Prefer an over-the-shoulder, side-rear, or another viewpoint that keeps the relevant screen area visible and readable while the person's eyes, head direction, and body posture credibly converge on that screen. When facial emotion provides the proof, a frontal or three-quarter view may lead and the screen may remain secondary. Record the priority, viewpoint, eyeline target, required screen content, occlusion limits, and text-negative-space requirement in the brief.
- When visual work is requested, describe the approved source assets, screen states, positioning and review conditions in the same page. Hand off to an available tool or a human producer. If a tool is unavailable, provide the brief and identify what remains unverified.
- Keep an approved design aesthetic and product facts when revising an existing slide. Change the smallest relevant set of elements unless the user asks for a new direction.

## Calibrate talk time

Read [timing-and-delivery.md](references/timing-and-delivery.md) whenever the user supplies a target duration, an actual recording/read time, or a slide-by-slide timing budget. Use the user's measured speaking rate when available; treat an unmeasured estimate as provisional. Track speech, demonstration and pauses individually on one timeline. Count overlapping intervals only once. Tighten ideas rather than merely deleting connective words. Recalculate after each material rewrite.

## Check the result

- For each page, test whether an audience can answer: what problem, what changed, and what did I see as proof? Across pages, remove repeated explanatory paragraphs while allowing purposeful repetition of a short theme or title.
- Check that every spoken claim has support in the source and is consistent with the visible screen. Verify that the promised action can be demonstrated at the allocated time.
- For every person-and-device visual brief, verify that its declared `person`, `screen`, or `balanced` priority is reflected in the viewpoint, focus, eyeline, occlusion, and readable evidence; reject a person looking at the device back or away from the visible screen when the screen carries the proof.
- For revisions, create a brief issue-to-fix checklist and verify every requested change against the new copy or artifact. Do not claim a timing target was met through a rough estimate if the user supplied an actual read time.
- For a requested presentation, hand off the current copy, demo beats, timing and approval scope. Use available authoring tools. Preserve one authoritative source. If full handoff checks are requested, use a compatible governance component.

## Typical outputs

- **Launch workflow:** the same title-named master MD through the requested narrative scope (normally L2), its current revision, confirmation scope and unresolved items.

- **Direction only:** 1–3 story directions with a recommended choice and rationale; no visual production unless requested.
- **Headline options only:** give ready-to-use Chinese lines in chat, rank a contextual favorite and explain the trade-off briefly unless the user requests copy alone. Follow requested wording, structure, count and format; do not expand to a full narrative.
- **One page:** takeaway, headline, necessary on-screen text, what the demo should prove, spoken note and estimated or calibrated duration. Supply a design brief only if requested.
- **Section:** ordered page map, transition sentences, total time, and any claim or asset that still needs confirmation.
- **Rewrite:** revised text and the requested changes actually applied, preserving unaffected approved content.
