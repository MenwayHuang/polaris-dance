<p align="center">
  <a href="https://polarisdance.online/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/polaris-dance-dark.webp">
      <source media="(prefers-color-scheme: light)" srcset="assets/polaris-dance.webp">
      <img src="assets/polaris-dance-dark.webp" width="1080" alt="Polaris Dance · 面向教学场景的 AI PPT Agent，戴星星圣诞帽的卡比在项目名旁起舞">
    </picture>
  </a>
</p>

<p align="center"><strong>一句话做课件，再一句话改课件。</strong></p>

<p align="center">
  <a href="https://polarisdance.online/"><strong>在线体验 ↗</strong></a>
  · <a href="#完整演示">看演示</a>
  · <a href="#课件示例">看课件</a>
  · <a href="#微信交流群">微信群</a>
</p>

## 从主题生成 PPT

告诉 Polaris Dance 这节课讲什么、讲给谁听。确认大纲后，它会逐页生成课件。

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>一句主题</strong>
      <p>给初一学生讲朱自清的《春》。</p>
    </td>
    <td width="50%" valign="top">
      <strong>完整要求</strong>
      <p>给高一学生讲正弦函数，用图像讲解五点作图法和函数性质。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="preview/1-spring/ours-3.jpg"><img src="preview/1-spring/ours-3.jpg" width="420" alt="《春》第 3 页，按盼春、绘春、赞春梳理课文结构"></a><br>
      <a href="result/1-春.pdf">《春》完整 PDF</a>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="preview/2-sine/ours-3.jpg"><img src="preview/2-sine/ours-3.jpg" width="420" alt="正弦函数第 3 页，标出五个关键点并连成正弦曲线"></a><br>
      <a href="result/2-数学.pdf">正弦函数完整 PDF</a>
    </td>
  </tr>
</table>

<details>
<summary>查看正弦函数的原始提示词</summary>

> 给高一学生讲一节课：正弦函数 y=sin x 的图像与性质。要讲清楚五点作图法、周期性、奇偶性、单调区间和最值，配合图像来讲

</details>

## 一句话修改指定页

《力学第一课》生成后，在对话框里指定页码和修改要求。

> 把第 3 页的标题改成浅绿色，标题和正文都换一种现有的字体。

| 修改前 | 修改后 |
| :---: | :---: |
| <a href="preview/edit-demo-before.jpg"><img src="preview/edit-demo-before.jpg" width="420" alt="第 3 页修改前，橙红色标题配粗体正文"></a> | <a href="preview/edit-demo-after.jpg"><img src="preview/edit-demo-after.jpg" width="420" alt="第 3 页修改后，标题变为浅绿色，正文换了字体"></a> |

[完整演示](#完整演示)从 2:03 开始展示对话修改，2:33 开始调整这一页的标题颜色和字体。

## 课件示例

前四份课件每份 8 页，《岳阳楼记》12 页。点击图片可以放大，点击下方的 PDF 可以查看整套课件。

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="preview/3-force/ours-2.jpg"><img src="preview/3-force/ours-2.jpg" width="420" alt="力学第一课第 2 页，从推车、拉弹簧、踢足球等生活场景引出力"></a><br>
      <strong>物理 · 力学第一课</strong><br>从推车、拉弹簧、踢足球这些生活场景引出力
    </td>
    <td width="50%" align="center" valign="top">
      <a href="preview/4-redis/ours-5.jpg"><img src="preview/4-redis/ours-5.jpg" width="420" alt="Redis 第 5 页，热点 Key 过期引发缓存击穿的流程"></a><br>
      <strong>后端 · Redis 缓存故障</strong><br>热点 Key 过期后，为什么会出现缓存击穿？
    </td>
  </tr>
</table>

| 课件 | 完整课件 | 同题对比 |
| --- | --- | --- |
| 语文 · 朱自清《春》 | [查看 PDF](result/1-春.pdf) | [逐页对比](compare/README.md#朱自清春) |
| 数学 · 正弦函数 | [查看 PDF](result/2-数学.pdf) | [逐页对比](compare/README.md#正弦函数) |
| 物理 · 力学第一课 | [查看 PDF](result/3-物理.pdf) | [逐页对比](compare/README.md#力学第一课) |
| 后端 · Redis 缓存故障 | [查看 PDF](result/4-redis.pdf) | [逐页对比](compare/README.md#redis-缓存故障) |
| 语文 · 范仲淹《岳阳楼记》 | [查看 PDF](result/5-岳阳楼记.pdf) | — |

[查看 Polaris Dance、豆包和 Claude Opus 5.5 的原始提示词、模型设置与对比说明 →](compare/README.md)

### 语文 · 范仲淹《岳阳楼记》

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="preview/5-yueyang/ours-1.jpg"><img src="preview/5-yueyang/ours-1.jpg" width="420" alt="《岳阳楼记》封面，水墨风格的岳阳楼与洞庭湖"></a>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="preview/5-yueyang/ours-11.jpg"><img src="preview/5-yueyang/ours-11.jpg" width="420" alt="《岳阳楼记》第 11 页，先天下之忧而忧，后天下之乐而乐"></a>
    </td>
  </tr>
</table>

**提示词**

> 做一份高中语文课的ppt课件，讲范仲淹《岳阳楼记》，要求至少涉及到写作背景、结构脉络、写景与抒情、思想境界。

12 页 · 16:9 · [查看完整 PDF](result/5-岳阳楼记.pdf)

<details>
<summary>展开 12 页</summary>

| | | |
| :--: | :--: | :--: |
| <a href="preview/5-yueyang/ours-1.jpg"><img src="preview/5-yueyang/ours-1.jpg" width="240" alt="《岳阳楼记》第 1 页"></a> | <a href="preview/5-yueyang/ours-2.jpg"><img src="preview/5-yueyang/ours-2.jpg" width="240" alt="《岳阳楼记》第 2 页"></a> | <a href="preview/5-yueyang/ours-3.jpg"><img src="preview/5-yueyang/ours-3.jpg" width="240" alt="《岳阳楼记》第 3 页"></a> |
| <a href="preview/5-yueyang/ours-4.jpg"><img src="preview/5-yueyang/ours-4.jpg" width="240" alt="《岳阳楼记》第 4 页"></a> | <a href="preview/5-yueyang/ours-5.jpg"><img src="preview/5-yueyang/ours-5.jpg" width="240" alt="《岳阳楼记》第 5 页"></a> | <a href="preview/5-yueyang/ours-6.jpg"><img src="preview/5-yueyang/ours-6.jpg" width="240" alt="《岳阳楼记》第 6 页"></a> |
| <a href="preview/5-yueyang/ours-7.jpg"><img src="preview/5-yueyang/ours-7.jpg" width="240" alt="《岳阳楼记》第 7 页"></a> | <a href="preview/5-yueyang/ours-8.jpg"><img src="preview/5-yueyang/ours-8.jpg" width="240" alt="《岳阳楼记》第 8 页"></a> | <a href="preview/5-yueyang/ours-9.jpg"><img src="preview/5-yueyang/ours-9.jpg" width="240" alt="《岳阳楼记》第 9 页"></a> |
| <a href="preview/5-yueyang/ours-10.jpg"><img src="preview/5-yueyang/ours-10.jpg" width="240" alt="《岳阳楼记》第 10 页"></a> | <a href="preview/5-yueyang/ours-11.jpg"><img src="preview/5-yueyang/ours-11.jpg" width="240" alt="《岳阳楼记》第 11 页"></a> | <a href="preview/5-yueyang/ours-12.jpg"><img src="preview/5-yueyang/ours-12.jpg" width="240" alt="《岳阳楼记》第 12 页"></a> |

</details>

## 在线体验

1. 打开 [Polaris Dance](https://polarisdance.online/)，输入「给初一学生讲力学第一课」，选择页数和比例。
2. 确认大纲，等待课件逐页生成。下方演示中的 8 页课件用时约 19 分钟。
3. 在对话框里输入「所有页加上页码」或指定某一页修改。说「撤销」可以撤回上一次修改。
4. 在页面右下角导出 PPTX 或 PDF。

中国大陆访问可能较慢，可以先看[课件示例](#课件示例)。

## 完整演示

这段 3 分钟的录屏演示了怎样生成《力学第一课》、在中断后继续生成，以及用对话修改课件。视频以 3 倍速播放。

https://github.com/user-attachments/assets/b6f2a6b3-5b67-4841-a0b2-c14a612d7c92

[查看仓库中的视频文件](demo/demo.mp4)

<details>
<summary>查看演示时间线</summary>

| 时间 | 操作 |
| --- | --- |
| 0:00 | 输入「给初一学生讲力学第一课」，选择 8 页、16:9，确认生成的大纲 |
| 0:49 | 网络中断后，点击「接着做完」 |
| 1:40 | 查看生成的 8 页课件，实际用时约 19 分钟 |
| 2:03 | 对话要求全篇加页码，修改第 3 页标题和第 7 页底图。Agent 询问第 7 页需要哪种黄色 |
| 2:33 | 明确第 7 页使用明亮暖黄色，并调整第 3 页标题颜色和字体 |

</details>

## 微信交流群

本项目仍在迭代中，欢迎加入交流群提意见，欢迎有想法的朋友们一起合作。

<p align="center">
  <a href="assets/wechat-group-qr.png"><img src="assets/wechat-group-qr.png" width="200" alt="Polaris Dance 微信交流群二维码"></a>
</p>

<p align="center">
  <a href="https://giphy.com/gifs/kirby-nintendo-dance-l0HlIDueXmcWNTPO0">
    <img src="https://media.giphy.com/media/l0HlIDueXmcWNTPO0/200.gif" width="96" height="72" alt="星之卡比跳舞（动画作者 Kéké）">
  </a>
</p>

---

本仓库展示 Polaris Dance 生成的课件和同题对比。[在线体验 Polaris Dance ↗](https://polarisdance.online/)
