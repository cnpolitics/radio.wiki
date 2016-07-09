## 播客管理员操作指南（三）：节目发布
核心发布流程：添加新节目，**生成**可供发布的节目内容，预览校对（并按需修订），确认无误后**布署**。

1. 在第 4 步所创建的目录下，找到 `source/_posts/` 文件夹（其下分文件夹保存的，是各频道、各期节目的发布内容，以 `.md` 文件形式存在）
2. 复制任一 `.md` 文件（更新文件名，与节目期号一致），用 Markdown 编辑器打开并更新内容（模仿既有格式）
3. 更新后保存以上 `.md` 文件，并在终端中输入**生成**命令（generate）：
	```shell
	hexo g
	```

4. 在终端中启动本地服务器（`hexo server`），打开 <http://localhost:4000> 预览播客网站的更新情况
5. 若在预览中发现节目信息有误，可重复上述 2、3、4 项以修订
6. 确认无误后在终端内关闭本地服务器（Control+C / Ctrl+C），并输入**布署**命令（deploy）：
	```shell
	hexo d
	```

7. 待布署完毕（时长依网速而定，可看到 `INFO  Deploy done: git` 信息出现），打开[播客网站][cnp-radio]或在播客客户端中浏览节目更新情况

免费的 Markdown 编辑器：Mac 的 [MacDown][macdown]，Win 的 [MarkdownPad][markdownpad]。

[cnp-radio]: http://cnpolitics.github.io/radio/
[macdown]: http://macdown.uranusjr.com/
[markdownpad]: http://markdownpad.com/
