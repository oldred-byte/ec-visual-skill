# 选图与分层 PSD 交付

仅在成图审核后按用户选择执行。收到单图拆层任务的子 Agent 直接执行下方“单图拆层”，不再提问、派工或打包。

## 选图与版本

- 以本次带编号的成图总览为准。支持单张、多个编号、区间、整组或全部，合并去重。“全部”包括已通过的两张样图，不含拼图、旧版、失败稿或原始素材。仅给“第 3 张”而两组都有时只澄清歧义项。
- 将修改清单与 PSD 清单分开记录。仅要求修改、只回复“图片可以”或未回答 PSD 选项，不默认拆层。已经选过的范围保留，不重复询问。仅回复“全部”且语义明确指 PSD，就按全部处理。
- 选中且无需修改的图可直接拆。需改的图先按原返工流程处理，保留旧版，展示新版等用户确认后再拆。原图有更新时只重做对应 PSD。用户明确不要 PSD，交付成图即可。

## 派工

主 Agent 核对每个编号的最新成图路径、文案和输出位置。单张可直接处理。多张或全部必须按图派给独立子 Agent，每个子 Agent 只处理一张完整图片，按并发容量分批，不按图层或工序分工。每个任务只传本图材料、下列要求和独立工作目录。若共用同一 Photoshop 实例，按文档隔离，无法隔离则串行保存。环境不支持子 Agent 时告知限制，按图顺序处理，不声称已并行。

## 单图拆层

Use the approved full-resolution image. Create one genuine, unflattened PSD with at most six top-level layers or groups. Separate independently editable elements within groups as needed. Adapt the groups to the image: clean inpainted background, shadows and light, props, main subject, foreground effects, external text.

Keep the original canvas, coordinates, scale, colors, light and visible pixels. Use clean transparent edges, separate cast shadows where possible, and reconstruct only occluded areas. Keep printed packaging on the product. Rebuild external copy as native editable text when possible, preserving wording and layout. Flag raster text or font substitutions.

Reopen the PSD. Verify dimensions, layer visibility, alignment, background with the subject hidden, and fidelity of the recomposed image. Never mask errors with a full-image overlay. Return the file path, checks and limitations.

## 汇总

- 在本任务目录的 `PSD/主图/` 或 `PSD/详情页/` 保留对应原文件名，仅改扩展名为 `.psd`。不覆盖原成图。仅为派生 PSD 允许拆层、补全、重建文字与合成，不得借此修补或替换已交付 PNG。
- 主 Agent 对照选图清单核对编号、版本、可打开性与检查结果。单图直接交付 PSD，多图将本次通过的 PSD 按主图和详情页分目录打包为 ZIP，核对压缩包清单。失败项单列原因，只重试失败项。无法导出或验证时如实标记，禁止将扁平图、预览或改扩展名的文件当作分层 PSD 交付。
