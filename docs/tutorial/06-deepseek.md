# 6. 配置 DeepSeek API

## 在官网取得自己的 API Key

1. 浏览器打开 [DeepSeek 开放平台](https://platform.deepseek.com/api_keys)，登录你自己的账户。
2. 找到 **API keys / API 密钥**页面，创建一份专用于 ZotNote 的 Key。名称只是帮助你识别用途。
3. 复制生成的完整 Key，保存在你自己的密码管理器。不要拍下或分享显示完整密钥的页面；平台可能只展示一次。
4. 通过官网核对 API 账户的可用额度、余额和 [实时价格](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)。网页聊天会员不自动等于 API 额度。本教程不代你充值或订购服务。

![DeepSeek 官网真实中文首次调用说明](images/deepseek-first-call-zh.jpg)

官网说明中的 `api_key` 对应你要填入的软件密钥；不需要在平板安装 Python、复制 curl 命令或修改代码。来源：[官方首次调用](https://api-docs.deepseek.com/zh-cn/)。

## 在软件内保存

1. ZotNote 设置 → **DeepSeek AI 设置**，或 AI 面板的更多菜单进入设置。
2. 在 **DeepSeek API Key** 输入框粘贴你的 Key，不加引号、空格或换行。
3. 初次可保留 **deepseek-flash**，适合较快问答和读图。`deepseek-v4-pro` 用于相应文本分析；自动读图会按当前实现选 Flash 视觉，不等于改变你全局选择。
4. 输出预算先使用较小档位练习；预算包括输出/思考，**不包括输入与图像，也不是金额上限**。
5. 点击 **保存**只保存配置，不发起模型请求。需要验证时，再主动点 **保存并测试连接**；测试会产生少量 API 用量。
6. 测试成功后，用一段不含隐私的短问题试问。若返回错误，先看 [排错](09-troubleshooting.md)，不要反复连续点击测试。

![DeepSeek 开放平台真实登录入口，不含账户和密钥](images/deepseek-sign-in.jpg)


![真机：DeepSeek 设置上部，API Key 输入框为空。仅展示配置入口与模型选项，没有保存任何真实密钥。](images/app-deepseek-settings.png)

真机：DeepSeek 设置上部，API Key 输入框为空。仅展示配置入口与模型选项，没有保存任何真实密钥。


![真机：向下滚动后的设置操作区。右下“保存”仅存配置，“保存并测试连接”会主动调用 API；本次截图未点击计费测试。](images/app-deepseek-settings-actions.png)

真机：向下滚动后的设置操作区。右下“保存”仅存配置，“保存并测试连接”会主动调用 API；本次截图未点击计费测试。

## 费用与发送范围

发送、重试、连接测试、整篇精读及多轮工具都可能增加你自己的 DeepSeek API 用量，图片和整页上下文也计输入。输出预算不保证总账单上限。

自动模式会按问题读取本篇、本库和允许的网络资料，可能发送相关正文、文字笔记、部分历史、讨论要点和图像。读图可能附整页上下文，不是只发小裁图。使用前确认有权把这些内容交给服务方。

除 DeepSeek 外，软件 AI 只走可确认的免费外部路径；额度/权限/费用不明则跳过，不自动购买或换收费服务。恢复备份后必须重新填写 Key，不能把“聊天恢复了”理解为密钥也恢复了。
