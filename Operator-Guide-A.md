## 播客管理员操作指南（一）：环境搭建
环境搭建操作共三步，依次安装 Git、Node.js、npm、Hexo CLI 四个基本工具。

#### 第 1 步：安装 Git
[下载并安装][git-download]，更多信息可参考[官方指南][git-get-start]。

#### 第 2 步：安装 Node.js 和 npm
1. [下载并安装 Node.js][node-download]
2. 打开本机的终端（命令行）工具，输入以下命令升级 npm（[官方指南含视频][npm-get-start]）：
	- Mac
		```shell
		sudo npm install npm -g
		```
		
	- Win
		```shell
		npm install npm -g
		```

3. 修复 npm 权限（[内含教程教程][fixing-npm-permissions]）

关于终端（命令行）工具可参考：[Mac][osx-terminal] 或 [Win][win-cmd]。

#### 第 3 步：安装 Hexo CLI（命令行工具）
1. 在终端中输入以下命令安装 hexo-cli：
	- Mac
		```shell
		sudo npm install hexo-cli -g
		```
		
	- Win
		```shell
		npm install hexo-cli -g
		```

2. 安装完毕后，可输入以下命令进行测试：
	```shell
	hexo -h
	```

若安装成功，会出现一组说明性文案。更多信息可参考[官方指南][hexo-doc]。

[git-download]: https://git-scm.com/download
[git-get-start]: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
[node-download]: https://nodejs.org/en/download
[npm-get-start]: https://docs.npmjs.com/getting-started/installing-node
[fixing-npm-permissions]: https://docs.npmjs.com/getting-started/fixing-npm-permissions
[osx-terminal]: http://blog.teamtreehouse.com/introduction-to-the-mac-os-x-command-line
[win-cmd]: http://windows.microsoft.com/zh-cn/windows-vista/open-a-command-prompt-window
[hexo-doc]: https://hexo.io/docs/index.html

* * *

#### 相关指南
-  播客管理员操作指南（一）：环境搭建
- [播客管理员操作指南（二）：发布工具](https://github.com/cnpolitics/radio/wiki/Operator-Guide-B)
- [播客管理员操作指南（三）：节目发布](https://github.com/cnpolitics/radio/wiki/Operator-Guide-C)
- [播客管理员操作指南（四）：工具升级](https://github.com/cnpolitics/radio/wiki/Operator-Guide-D)
- [播客管理员操作指南（五）：协同工作](https://github.com/cnpolitics/radio/wiki/Operator-Guide-E)