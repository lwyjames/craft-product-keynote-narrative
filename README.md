# 叙事与文案

原名产品发布叙事与讲解词。技术名为 `craft-product-keynote-narrative`。从几条卖点出发，组织章节，写逐页标题、上屏短句、演示重点和口播，并按同一时间轴校准时长。

**[工作流指导书](docs/product-keynote-workflow-guide.md)**　给出一条产品事实，试写标题，再核对一页讲解的时间。

## 直接试写

> 阅读助手可以把想读的书加入清单，也能把摘录保存在笔记里。请给书单页写三条标题，选一条主推，配一句口播。不要补充其他功能。

独立标题、讲解词、方向讨论、局部改稿和校时可直接进行。正式项目可先做 L1 叙事框架，或从已有框架展开 L2 逐页叙事。只提取讲稿时不改主文档。

| 要解决的问题 | 参考 |
|---|---|
| 标题如何取舍 | [审稿优先顺序和六种句式](references/keynote-headlines.md) |
| 演示与口播如何合并计算 | [时间轴与试读](references/timing-and-delivery.md) |
| 如何从单句做到逐页主稿 | [工作流指导书](docs/product-keynote-workflow-guide.md) |

## 使用与兼容

保留 [SKILL.md](SKILL.md) 所在的完整目录结构，通过宿主支持的方式加载。下载源码不会自动更新个人版本。基础写作不需要 Python 或其他 Skill。

正式主稿若要使用结构校验和只读视图，请配合支持 launch_master v2、--scope 和 --view 的[内容统筹](https://github.com/lwyjames/presentation-storyboard-governance)。缺少相应组件时仍可交付文字，并注明哪些检查未做。已有《发布叙事.md》沿用原文件和确认范围，勿只因升级而另建正本。新稿可按项目标题命名。

[更新记录](changelog.md) · [维护者 · 发行前核查清单](docs/release-checklist.md)
