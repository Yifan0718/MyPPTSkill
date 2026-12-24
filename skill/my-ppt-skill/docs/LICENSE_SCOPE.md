# Fork 来源、版权与许可范围

## 项目来源

**MyPPTSkill 是 [GordenSun/GordenPPTSkill](https://github.com/GordenSun/GordenPPTSkill) 的 fork。**

- 上游作者：GordenSun。
- 本次对照基线：1.0.20。
- 上游基线提交：[7d4a61cbd8363b92e4a30784f8ca460a0a2b0a33](https://github.com/GordenSun/GordenPPTSkill/tree/7d4a61cbd8363b92e4a30784f8ca460a0a2b0a33)。
- 定制维护者及修改版权署名：**Yifan0718**。
- 联系邮箱：[liuyifan111111@gmail.com](mailto:liuyifan111111@gmail.com)。

上游身份、版权和许可不会因重命名而移除。功能差异见[完整差异说明](UPSTREAM_DIFFERENCES.md)，发布文件的来源分类见[文件来源清单](SOURCE_MAP.md)。

## 分层许可

| 内容 | 权利归属与适用许可 |
|---|---|
| 继承的上游代码、规则及技能元数据 | 保留 GordenSun 的原版权和 [LICENSE](../LICENSE) 中的 MIT 条款 |
| 上游文件中的新增与修改部分 | Yifan0718 有权许可的贡献采用 MITNC-1.0，见 [LICENSE-MODIFICATIONS](../LICENSE-MODIFICATIONS)；同一文件中的上游部分继续保留原归属 |
| 本 fork 新增的代码、规则、文档与配置 | Yifan0718 有权许可的部分采用 [MITNC-1.0](../LICENSE-MODIFICATIONS) |
| 模板的 intro.md、detail.json 等结构化资料 | 上游 [NOTICE.md](../NOTICE.md) 将这些资料列为 MIT；继承部分保留上游归属，新增修改按本 fork 的 MITNC-1.0 许可 |
| 模板 PPTX 内的视觉设计、插画及装饰素材 | 归原模板作者，继续遵守上游 [NOTICE.md](../NOTICE.md) 及适用的原素材授权，不纳入本 fork 对新增代码的 MITNC-1.0 授权 |
| 从模板渲染的 preview、缩略图 | 沿用原模板视觉素材的许可 |
| 模板的缩略图、视图等封装调整 | 调整工具的代码按贡献来源分别适用 MIT 或 MITNC-1.0 许可；调整不改变模板原内容的权利归属，也不授予整份模板新的使用权 |
| 随包Latin Modern/Math字体及完整上游包 | 保留GUST Font License及上游版权材料，详见[字体资源](../references/bundled-fonts.md) |
| 自动取得的Fandol字体 | 使用机器直接取得固定官方包；GPLv3及字体嵌入例外随缓存保留，公开Skill只携许可与校验清单 |
| 其他第三方依赖、字体、论文图片、用户输入素材 | 继续适用各自许可和权利范围 |

## 新增与修改部分的使用条件

Yifan0718 的原创贡献采用 MITNC-1.0（MIT + NO CLAUDE）。除 Anthropic 及第 2 条列明的其他排除方外，用户可按协议使用、修改和分发原创内容，包括用于商业目的。分发副本或实质性部分时，须保留版权、许可声明和第 2 条。再分发、再许可和衍生作品也须遵守第 2 条。

独立用户可为自身与 Anthropic 无关的目的选择工具和服务。此类使用不会授予 Anthropic 或其关联方保留相关内容、用其训练或评估模型等权利。完整条款见 [LICENSE-MODIFICATIONS](../LICENSE-MODIFICATIONS)。

分发同时包含上游代码和本 fork 修改的文件时，请一并保留 GordenSun 的 [MIT 许可](../LICENSE)、Yifan0718 的 [MITNC-1.0 许可](../LICENSE-MODIFICATIONS) 和适用的来源说明。

## 模板不能按代码许可处理

上游 LICENSE 明确把源代码 MIT 与模板的单独非商业声明分开；NOTICE 说明原视觉素材仍归原作者，维护者不能代替原作者授予商业许可。上游 README 另有“禁止任何二次分发／商业使用”的表述。本 fork 保留这些限制，不将代码 MIT 扩展到模板视觉资产，也不自行放宽上游声明。

公开发布代码、规则和文档，与再分发包含第三方视觉素材的完整模板包，是不同范围。发布包含模板素材的包前，应确认原素材许可或取得相应授权；清除广告缓存、改页码、修改视图、增加自己的代码，都不改变这一点。

## 更新后保持归属

README、差异说明、来源清单及本 fork 的许可文件纳入定制更新保护。上游更新不能用新的作者声明覆盖本 fork 的贡献归属，也不能删除既有许可说明。合入新上游内容时仍保留其归属，按实际文件更新来源清单；发现许可或规则明显冲突时先明确处理，不以自动更新默许改许可。
