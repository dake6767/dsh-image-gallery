# Nano Banana 3 · 第二辑实测

参考 [小耳 Jane 的中文译文](https://x.com/xiaoerzhan/status/2130545891790688767) 和 [Google Cloud 原文](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana?hl=en)。本批为重新设计的题材与提示词。体验券用分层 SVG，其余为 1K 图片。

<a id="nb3-ticket"></a>

## 01　一日字匠 · 改票面

| 体验券 |
| --- |
| ![体验券](images/nb3-ticket.png) |

画廊展示 PNG 预览。请下载下方 SVG 文件，在支持 SVG 文字的编辑器中打开。插件解析出标题、日期、场次、价格四个文字层。试着把价格改成 ¥128，再隐藏所有文字检查纸纹。

[文字分层 SVG](images/nb3-ticket.svg) · [模型预览](images/nb3-ticket.png)

> 4:5 竖版，设计一张独立书店的活字印刷体验券。奶油色粗纸，墨蓝和朱红双色套印。上半部是一只手拿着木活字的版画插图，右边压一条红色竖线。下半部留出清晰的信息区。大标题「一日字匠」，下面独立排「06 月 12 日」「下午场」「¥58」，最下方有一条齿孔撕线。让标题、日期、场次、价格各用独立的 SVG text 元素，文字后方保留干净纸纹，留出改成三位数价格的空间。只出现上述四段文字。

<a id="nb3-wind-chime"></a>

## 02　玻璃风铃 · 换底色

| 初版 | 复试 |
| --- | --- |
| ![初版](images/nb3-wind-chime.png) | ![复试](images/nb3-wind-chime-test.png) |

两版都能去掉外部背景。玻璃中央采样的不透明度均为 100%，条纹无法透过玻璃。仅适合用作透明底贴图。

[初版](images/nb3-wind-chime.png) · [复试](images/nb3-wind-chime-test.png)

> 3:4 竖版透明 PNG。单独一只手工吹制的淡青色玻璃风铃，薄壁玻璃上有两道弧形高光和稀疏气泡，里面的细铜铃舌透过玻璃可见。下方垂一条不透明的朱红色纸签。顶端挂绳和纸签完整入画，四边留白。玻璃中央半透明，边缘反光明亮，纸签保持实色，风铃外部完全透明。不画背景、棋盘格、投影和文字。

> Create an isolated hand-blown pale cyan glass wind chime for compositing in a 3:4 RGBA PNG. Real optical transmission through the dome is the main test. Set actual alpha in the broad central glass to 0.15–0.30 so any colored pattern placed behind it stays clearly visible. A thin cyan rim, tiny air bubbles and two curved specular highlights may be denser. No opaque white or gray fill behind the dome. Inside hangs a narrow brass clapper. An opaque vermilion rectangular paper strip hangs below. Keep the cord and strip fully in frame. Outside the chime alpha is zero. No text, shadow, background, simulated transparency or checkerboard.

<a id="nb3-submarine"></a>

## 03　深海观察站 · 前后景

| 深海观察站 |
| --- |
| ![深海观察站](images/nb3-submarine.jpg) |

海藻、潜艇和光束层次清晰，海藻对艇尾的遮挡比预想少。可送入画布练习「拆图层 → 拆素材」。本次只生成了整图。拆分图层需要另行操作。

[完整场景](images/nb3-submarine.jpg)

> 16:9 横幅，复古自然科学插画。远景是由明到暗的蓝色海水和从水面倾斜照下的光束，中景是一艘橙黄色双人潜水艇，轮廓简洁，舷窗清楚。前景左下角伸出深墨绿扇形海藻，遮住潜水艇尾部约六分之一。右上方留出一大片空水域。三段景深的明度明显不同，海藻、艇身和光束边缘清楚。无标题，无边框。

<a id="nb3-station-florist"></a>

## 04　旧站花店 · 固定机位

| 空车站 | 包花台 | 花桶 |
| --- | --- | --- |
| ![空车站](images/nb3-station.jpg) | ![包花台](images/nb3-station-counter.jpg) | ![花桶](images/nb3-station-florist.jpg) |

后两步各自引用上一步的成图。来回切换，观察左墙圆钟、三扇拱窗、右侧绿柱和地砖交点。

[空车站](images/nb3-station.jpg) · [加包花台](images/nb3-station-counter.jpg) · [加鲜花](images/nb3-station-florist.jpg)

> 空车站
>
> 16:9 横幅，旧火车站候车室改造前的室内摄影。相机位于正门中央，高 1.5 米，等效 35 mm 镜头，水平正视。后墙三扇等高拱窗，中间窗下有铸铁暖气片，左墙一只圆钟，右侧一根墨绿色承重柱。地面是黑白棋盘砖。上午自然光，空房间，没有家具和人物。

> 参考空车站
>
> 只在左侧圆钟下增加一张两米长的白蜡木包花台，台面上放一卷牛皮纸。锁定机位、构图、三扇拱窗、暖气片、承重柱位置和地砖透视。

> 参考已加入包花台的图
>
> 只在右侧绿柱脚边摆三个高度不同的镀锌花桶，分别插白色马蹄莲、橙色郁金香和尤加利叶。保留原来的光线、镜头、门窗、柱子、地砖、包花台和纸卷。

<a id="nb3-lantern-blue"></a>

## 05　入夜以后 · 只改灯座

| 原图 | 白色为可编辑区域 | 换色后 |
| --- | --- | --- |
| ![原图](images/nb3-night-lantern.jpg) | ![白色为可编辑区域](images/nb3-lantern-mask.png) | ![换色后](images/nb3-lantern-blue.png) |

复用第一辑海报，只圈出金属底座。¥129 价签和灯光肉眼看起来保留良好，遮罩外仍有细微像素变化。

[第一辑原图](images/nb3-night-lantern.jpg) · [编辑遮罩](images/nb3-lantern-mask.png) · [湖蓝灯座](images/nb3-lantern-blue.png)

> 使用第一辑露营灯原图，遮罩白色部分允许修改。
>
> 只把圈内露营灯底座的橙红油墨改为湖蓝色。沿用原有网点密度、深色描边、磨损和高光。保持灯罩亮度、森林、纸纹、票根、价格和下方三枚图标原样。

<a id="nb3-fig-sign"></a>

## 06　夏末庭院 · 品牌延展

| 原品牌板 | 店招 | 封口贴 |
| --- | --- | --- |
| ![原品牌板](images/nb3-fig-brand.jpg) | ![店招](images/nb3-fig-sign.jpg) | ![封口贴](images/nb3-fig-sticker.png) |

两张新图分别参考第一辑的同一张品牌板。叶形和色调接近，轮廓细节有差异。品牌定稿建议换回原始标志。

[第一辑品牌板](images/nb3-fig-brand.jpg) · [搪瓷店招](images/nb3-fig-sign.jpg) · [棉纸封口贴](images/nb3-fig-sticker.png)

> 店招
>
> 16:9 横版街景摄影。提取参考图纸盒上的深靛蓝五裂叶作为唯一标志，保持叶脉缺口、五个叶尖和长宽比。将标志制成白色石灰墙上的立体搪瓷店招，右侧平排中文「夏末庭院」。清晨侧光，在墙面留下轻薄投影。只出现标志和指定中文，不展示包装样品。

> 封口贴
>
> 1:1，透明 PNG。把参考图纸盒上的深靛蓝五裂叶印在一枚圆形米白色棉纸封口贴中央。保持叶尖数量、叶脉缺口、方向和颜色，标志占圆形直径的六成。只显示一枚正视封口贴，外部透明，无文字和阴影。
