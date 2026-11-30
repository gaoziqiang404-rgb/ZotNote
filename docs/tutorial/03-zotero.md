# 3. 连接 Zotero 个人文库

## 先在电脑端准备

1. 在 Zotero 电脑版整理一篇练习论文和集合。
2. 进入 Zotero 的 **设置/首选项 → 同步**，确认登录的是你准备连接的账号。
3. 点击电脑端同步按钮，等待完成。ZotNote 读取的是云端个人文库，电脑上尚未同步的条目不会自动出现在平板。
4. 题录与 PDF 是两条同步链路；先连接题录，再看 [第4章](04-files.md) 排查附件。

## 为 ZotNote 单独建立一个访问密钥

当前公开版尚未配置 Zotero OAuth，菜单中的账号授权入口不可当作已可用登录方式。**请走“使用访问密钥连接”**，不要把 Zotero 密码填入 Key 输入框。

1. 在平板打开 **连接 Zotero → 使用访问密钥连接**。
2. 点击 **打开 Zotero 授权设置**，或在浏览器打开 [Zotero 专用 Key 页面](https://www.zotero.org/settings/keys/new?name=ZotNote&library_access=1&notes_access=1&write_access=1)。需要先登录你自己的 Zotero 网站账号。
3. `Key Name` 填 `ZotNote`，方便日后只撤销本应用的权限。
4. 对个人库勾选 **Allow library access**、**Allow notes access**、**Allow write access**，分别对应读取文库、读取笔记和写入同步内容。只读权限不能完成回传。
5. 群组权限保持 **None**。当前主要支持个人文库，不要因为授权页有群组选项就以为已经支持群组同步。
6. 核对账号和权限后，由你在官网保存/创建 Key。把生成的密钥复制到 ZotNote 的访问密钥输入框，点击 **连接**。
7. 回到文库，执行同步，核对练习集合、文献标题和附件。

![Zotero 官网实际 New Key 权限页局部，未创建或展示密钥](images/zotero-key-permissions.jpg)

图为官网实际页面局部，裁去账号区域；展示专用名称与三项个人库权限，没有点击 Save Key。群组权限在下面，保持 None。界面是英文，逐项与上面步骤对应即可。


![真机：ZotNote 的访问密钥连接窗口。截图输入框为空，没有建立账户连接；填写自己的专用 Key 后再点“连接”。](images/app-zotero-key.png)

真机：ZotNote 的访问密钥连接窗口。截图输入框为空，没有建立账户连接；填写自己的专用 Key 后再点“连接”。

## 怎样判断连对了

- 软件能读取你预期的个人集合和练习条目。
- 不只是显示一个昵称或“已填写”；还要看同步结果和实际内容。
- Key 只能连接它获授权的账户。备份恢复了某个原账户的文库后，应接回原账户，不要随意混用其他账号。

如果提示权限不足，回官网核对这份 Key 的权限；若泄露，先在官网撤销，再创建新 Key。不要把 Key 发到聊天、截图或 GitHub Issue。官方说明：[Web API 身份验证](https://www.zotero.org/support/dev/web_api/v3/basics)、[同步](https://www.zotero.org/support/sync)。
