# DSH Image Gallery

[DSH Excalidraw Canvas](https://github.com/dake6767/dsh-excalidraw-canvas) 的参考画廊。共 21 个案例使用 Nano Banana 3 生成。打开画布右侧的「参考画廊」，选择「Nano Banana 3」即可浏览。

[查看案例与提示词](gallery.json) · [原始图片](images/) · [供插件读取的索引](https://raw.githubusercontent.com/dake6767/dsh-image-gallery/main/gallery.json)

## 第二辑 · 从一张图继续设计

在画廊中搜索「第二辑」，可以找到 6 组新案例。点「查看来源」获取每一步的提示词、底图和配套文件。

[查看第二辑全部案例](vol-2.md) · [可编辑体验券 SVG](images/nb3-ticket.svg) · [旧站花店三步改造](vol-2.md#nb3-station-florist) · [灯座局部换色](vol-2.md#nb3-lantern-blue)

## 试试在画布上继续设计

| 改价签 | 移动前景 | 检查透明背景 |
| --- | --- | --- |
| [![咖啡](images/nb3-coffee-price.jpg)](images/nb3-coffee-price.jpg) | [![山谷列车](images/nb3-mist-depth.jpg)](images/nb3-mist-depth.jpg) | [![茶山贴纸](images/nb3-tea-badge.png)](images/nb3-tea-badge.png) |
| 把咖啡海报放上画布，选「拆图层 → 改文字」。检查价格能否单独改成 ¥88。 | 选「拆图层 → 拆素材」，在对话中确认。移动近处的松枝，检查桥墩和河谷是否完整。 | 把贴纸放在深色矩形上，再换成浅色。观察白色模切边外面的区域。 |

画廊卡片展示平面图片。「已验证」指已用所列模型和提示词实际出图。改字和拆素材是后续练习，可能需要调用模型，结果取决于图片与模型。直接使用贴纸原图检查透明度无需重新生成。

## 同一种版式，换一个题材

| 练习 | 第一版 | 创意变体 |
| --- | --- | --- |
| 上新构图 | [红苹果](images/nb3-apple-hero.jpg) | [潮汐花器](images/nb3-tide-vase.jpg) |
| 卖点排版 | [咖啡豆](images/nb3-coffee-price.jpg) | [露营灯](images/nb3-night-lantern.jpg) |
| 标题穿插 | [跑鞋](images/nb3-running-depth.jpg) | [锦鲤](images/nb3-koi-type.png) |

茶山贴纸、服务图标和锦鲤采用透明 PNG。点「用同款」后，选择「透明背景」可尝试复现。锦鲤海报请放在浅色底上查看。

## 维护案例

1. 将 JPEG、PNG 或 WebP 原图放入 images/。在 gallery.json 中添加记录，并同步更新 totalCases。
2. 保持 id 稳定，画布通过 `official:<id>` 关联收藏和作品来源。相同路径替换图片时，更新 imageRevision 为文件 SHA-256 的前 16 位十六进制字符。
3. 在 model 中填写实际生成模型。仅为已实测的案例设置 verified。保留来源链接，在 usage 中区分已有结果与后续练习。
4. 发布到 main 后，画廊每天首次打开时自动检查更新，也可以手动刷新。详见[索引说明](https://github.com/dake6767/dsh-excalidraw-canvas/blob/main/docs/GALLERY.md)。

提示词基于公开分享的技巧独立改写，作者链接指向灵感来源。示例图由模型生成，价格、规格与活动信息均为演示内容。使用前请核对相关素材与模型的授权条件。
