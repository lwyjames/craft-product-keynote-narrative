# 叙事与文案

用一句产品事实写三条标题，再只缩短主推。

**[下载候选安装包 ZIP](https://github.com/lwyjames/craft-product-keynote-narrative/raw/refs/heads/main/downloads/craft-product-keynote-narrative-20261229-rc1.zip)**　·　**[工作流指导书](docs/product-keynote-workflow-guide.md)**

无需 GitHub 账号。下载后保留完整 ZIP。此包已做离线检查，ChatGPT 和 WorkBuddy 的实际导入均待验证。

### 1　选择你使用的平台

- [ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)　插件（Plugins）→ Skills → 添加（Add）→ 从电脑上传。确认来源可信，按提示选包，查看扫描结果。
- [WorkBuddy](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)　技能 → 添加技能 → 上传技能。导入后在“已安装”里确认已开启。

找不到上传入口，先确认账号权限。若平台不接受这个 ZIP，保留提示和文件名反馈给维护者。不用反复下载或手动改包。

### 2　第一次使用

新开对话，选择「叙事与文案」。若只显示英文，找 `craft-product-keynote-narrative`。发送下面这句，有调用提示时核对名称。

```text
读者可以把想读的书加入清单。请给出三条中文标题，保留“清单”二字，选出主推，并说明画面要证明什么。
```

### 3　第一次修改

在同一对话接着发。

```text
只改主推标题，保留“清单”，控制在 8 个汉字以内。其余两条和演示画面都保留。把改前、改后并排给我。
```

三条都含“清单”。修改后主推不超过八个汉字，其余两条和画面保留。

## 更多用法和本地运行说明

原名产品发布叙事与讲解词。技术名为 `craft-product-keynote-narrative`。从几条卖点出发，组织章节，写逐页标题、上屏短句、演示重点和口播，并按同一时间轴校准时长。

需要源码时，选 main 分支的 Code → Download ZIP。源码包和上面的单项候选包用途不同。仅阅读指导书或做文字练习，无需配置本地制作工具。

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
