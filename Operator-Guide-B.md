## 播客管理员操作指南（二）：发布工具
借助 SourceTree，两步安装政见播客发布工具。

#### 第 4 步：用 SourceTree 下载播客发布工具
1. [下载并安装 SourceTree](https://www.sourcetreeapp.com)
2. 按引导注册、登录 Atlassian 帐户，并建议在「偏好设置」中将语言设为「English」
3. 添加自己的 GitHub 帐户
	- 点击主界面右上角齿轮图标
	- 点击 Setting… > Add Account…
	- 依提示添加 GitHub 帐户
4. 点选「Remote」面板，在「GitHub」分组下找到 `cnpolitics/radio` 并「Clone」到本地，生成一个新的文件夹

#### 第 5 步：安装播客发布工具
1. 在终端中，通过 `cd` 命令进入到第 4 步所生成的文件夹
2. 输入以下命令安装：
	```shell
	npm install
	```

3. 待上述过程完成后，输入以下命令启动本地服务器：
	```shell
	hexo server
	```

4. 完成后将出现提示信息 `Hexo is running at http://localhost:4000/`，在浏览器中打开 <http://localhost:4000> 即可预览由本地服务器虚拟的网站
5. 在终端中按 Control+C (Mac) 或 Ctrl+C (Win) 可关闭本地服务器，进行后续操作

* * *

#### 相关指南
- [播客管理员操作指南（一）：环境搭建](https://github.com/cnpolitics/radio/wiki/Operator-Guide-A)
-  播客管理员操作指南（二）：发布工具
- [播客管理员操作指南（三）：节目发布](https://github.com/cnpolitics/radio/wiki/Operator-Guide-C)
- [播客管理员操作指南（四）：工具升级](https://github.com/cnpolitics/radio/wiki/Operator-Guide-D)
- [播客管理员操作指南（五）：协同工作](https://github.com/cnpolitics/radio/wiki/Operator-Guide-E)