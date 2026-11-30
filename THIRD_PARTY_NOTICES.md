# 第三方组件与上游参考

- Android SDK 与平台 API：Google / Android Open Source Project，按各组件许可使用。
- AndroidX Ink 1.0.0：Android Open Source Project，Apache License 2.0；包含随 AAR 分发的原生组件，具体通知以依赖包为准。
- OkHttp 4.12.0 与 Okio：Square 及贡献者，Apache License 2.0。
- desugar_jdk_libs：Google / OpenJDK 项目，按其许可及第三方通知使用。
- JUnit 4.13.2：Eclipse Public License 1.0，仅测试依赖。
- JSON-java：测试依赖，按对应版本的上游许可使用；应用运行时使用 Android 平台 JSON API。
- Gradle Wrapper / Gradle：Apache License 2.0。

本项目没有复制享做或 ZotPaper 的源代码、笔刷资源、图标或私有文件格式。

协议与实现参考：

- https://www.zotero.org/support/dev/web_api/v3/start
- https://www.zotero.org/support/dev/web_api/v3/oauth
- https://www.zotero.org/support/dev/web_api/v3/file_upload
- https://www.zotero.org/support/sync
- https://github.com/zotero/zotero/blob/main/chrome/content/zotero/xpcom/annotations.js
- https://developer.android.com/develop/ui/compose/touch-input/stylus-input/about-ink-api
- https://developer.android.com/develop/adaptive-apps/cookbook/stylus-palm-rejection

## 0.14.0 新增解析与本地文字识别

- PdfBox-Android 2.0.27.0，Tom Roush / Apache PDFBox 贡献者，Apache License 2.0；含 FontBox 与随包资源的上游通知。应用用其读取书签和定位文字。项目及许可：[PdfBox-Android](https://github.com/TomRoush/PdfBox-Android)、[Apache PDFBox](https://pdfbox.apache.org/)。
- PDFBox 传递依赖 Bouncy Castle（bcprov/bcpkix/bcutil），按其 MIT 风格许可证及相应通知使用：[Bouncy Castle licence](https://www.bouncycastle.org/licence.html)。本版为 bcprov/bcpkix/bcutil-jdk15to18 1.72；PDFBox 的 LICENSE/NOTICE 与 Bouncy Castle 许可副本置于应用 assets/licenses，并随发行包保留。
- Google ML Kit Text Recognition Chinese 16.0.1、Google Play services tasks/vision 及其传递组件。中文识别模型随 APK 分发，适用于中文和拉丁文字。Google 组件及模型受其软件许可/服务条款约束，并非本项目开放源码的一部分；本应用按上游方式集成，不提供第三方模型源码。参见[官方 Android 集成与版本说明](https://developers.google.com/ml-kit/vision/text-recognition/v2/android)、[ML Kit 条款](https://developers.google.com/ml-kit/terms)。本实现把页面位图交给设备本地识别器，没有添加云端识别接口。

ZotNote 的使用许可不代表上述第三方组件/模型的再许可；发行时应一并保留上游适用许可及通知。

## 0.27.15 Nature工作流适配

使用用户本地nature-paper-card 1.2.0与nature-reader 2.2.0的精读结构、证据分层和来源定位要求，重新编写Android规则与原生执行器；不打包原SKILL.md、Python脚本、外部模型或付费资料。规则来源版本及SKILL.md SHA-256记录在assets/nature-skills/reading.json。名称用于说明工作流来源，不表示Nature期刊、出版机构或DeepSeek对本应用的认证。

## 0.27.24 离线回答排版

- CommonMark Java 0.24.0及同版本GFM Tables扩展，Robin Stocker及贡献者，BSD-2-Clause。仅解析语法树，应用自行用Android原生控件展示，不执行HTML或加载远程图片。上游：https://github.com/commonmark/commonmark-java/tree/commonmark-parent-0.24.0 。许可副本：assets/licenses/commonmark-LICENSE.txt。
- JLaTeXMath Android 0.2.0，Dimitry Ivanov及JLaTeXMath贡献者，GPL-2.0-or-later，带上游独立模块链接例外；库未修改，离线解析和绘制公式，不调用服务器。上游：https://github.com/noties/jlatexmath-android/tree/android 。许可、例外及GPL全文：assets/licenses/jlatexmath-android-LICENSE.txt、jlatexmath-android-COPYING.txt；随库字体许可位于其assets/org/scilab/forge/jlatexmath/fonts/licences。对应公开源码：https://repo.maven.apache.org/maven2/ru/noties/jlatexmath-android/0.2.0/jlatexmath-android-0.2.0-sources.jar 。未加入可选希腊文/西里尔文字字体包。

## 第三方材料与自有代码边界

上述第三方组件保留原许可，项目的仅使用、非商业条款仅覆盖有权按该条款许可的独立自有工作，不会限制第三方原许可所授予的权利。JLaTeXMath 的独立模块链接例外不取消库自身及字体的许可、通知和源码义务。

发行附件另提供未修改的 JLaTeXMath Android **v0.2.0 完整上游源码**，包含构建文件与许可，不能只用 Maven 的 Java sources.jar 代替。来源：[官方 v0.2.0 标签](https://github.com/noties/jlatexmath-android/tree/v0.2.0)。附件 `jlatexmath-android-v0.2.0-source.zip` 的 SHA-256：`b0068f3bbf3ae42951b8df49751f851884f1b0a7bf85e377c214c64dcac8ce83`。上游原样归档包含其他子模块，不表示本 APK 打包了所有这些模块。

应用内及作者私有工程中的 `app/src/main/assets/licenses/` 保留 PDFBox、Bouncy Castle、CommonMark、JLaTeXMath 的许可/通知。Google ML Kit 组件和模型按其原条款使用，不作为本项目自有源码提供或重新许可。

从0.27.38-beta.1起不公开ZotNote自有源码。公开分发仍提供此处列明的第三方许可和未修改公式库完整上游源码；这些独立组件不适用ZotNote自有代码的闭源限制。
