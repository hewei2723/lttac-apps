# BaseOffice（轻办公）

**3 MB 的安卓文档阅读器**：不装 Office，也能打开 PPT、Word、Excel、PDF、EPUB、Markdown。
纯本地解析、完全离线、无广告、免登录，Android 5.0 及以上可用。

> A 3 MB Android document viewer. Opens PPT, Word, Excel, PDF, EPUB and Markdown
> without installing Office. Fully offline, no ads, no account. Android 5.0+.

- 官网 / Website: <https://office.lttac.cn/>
- 包名 / Package: `cn.lttac.office`
- 支持 / Formats: `.doc .docx .xls .xlsx .csv .ppt .pptx .pdf .md .epub .txt`
- 体积 / Size: 约 3.1 MB（arm 版 3,259,453 字节）
- 曾用名 / Former names: LitePreview、AirReads（包名 `cn.lttac.office` 始终未变）
- 作者 / Author: hewei2723（个人开发者）· hewei2723@qq.com

## 下载 / Download

最新版在 [Releases](../../releases/latest)（当前 v1.26.120401）：

| 架构 | 文件 | 适用 |
|---|---|---|
| arm64-v8a + armeabi-v7a | `BaseOffice-arm.apk`（v1.26.120401 资产名仍为 `AirReads-arm.apk`） | 绝大多数安卓手机、平板、电视盒子 |
| x86_64 | `BaseOffice-x86_64.apk`（同上，资产名 `AirReads-x86_64.apk`） | 模拟器、WSA、Chromebook |

安装包已签名（CN=hewei2723, OU=lttac），可直接覆盖安装升级。

## 能做什么

- **PPT 放映**：`.ppt` / `.pptx` 全屏播放，分步动画，点击或音量键翻页；安卓电视盒子上可以播课件。
- **Excel 表格**：宽表一键切卡片视图（每行一张卡，竖着滑到底）；拖拽调行高列宽、按列排序、多值筛选、单元格批注、多色富文本、框选复制。
- **Word 文档**：大纲跳转、全文搜索、选字复制，支持轻量修改（文字/颜色/字号）并另存为旧格式。
- **PDF**：智能切白边放大正文，双指缩放，水印批注完整显示，常用文件二次打开走缓存。
- **电子书**：EPUB / TXT / Markdown 原生连续流渲染，缩放实时重排字号，OLED 纯黑模式。
- **加密文档**：Word / Excel / PowerPoint / PDF 支持密码打开（只读），可记住密码。

## 为什么这么小

三个自研 C++ 引擎（Word / Excel / PPT）+ 自研 PDF 引擎，没有 WebView、没有 Chromium、没有 Office 运行时，
所以安装包只有 3 MB 左右，冷启动快，老机型也能跑。

## 隐私

- 不联网也能用：解析和渲染全部在设备本地完成，文档不上传。
- 不需要账号，没有广告。
- 使用统计（Google Firebase Analytics）只收集匿名的使用事件（时长、格式、机型），
  绝不包含文件名、路径、正文或搜索关键词，可在应用内设置中随时关闭。

隐私政策全文：<https://office.lttac.cn/privacy/>

## 常见问题

**能在电视盒子上用吗？** 能，Android 5.0+ 的盒子侧载 APK 后可直接全屏放映 PPT；建议接鼠标或空鼠操作，
遥控器方向键支持仍在完善。

**需要联网吗？** 不需要，飞行模式也能打开文档。

**要注册吗？** 不用，也没有广告。

**能编辑吗？** Word / Excel 支持轻量编辑（文字、颜色、字号），复杂排版请用桌面软件。

**和 WPS / Office 的区别？** 体积小两个数量级，只做查看与轻编辑，不联网、无账号、无广告、不上传文档。

## 许可

本仓库仅用于分发安装包与发布说明，应用源码不公开。二进制安装包可自由下载用于个人使用；
如需商业授权或 OEM 集成，请联系 hewei2723@qq.com。
