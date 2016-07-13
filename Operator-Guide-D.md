## 播客管理员操作指南（四）：工具升级
播客发布工具由一系列软件包（package）构成，版本管理主要基于 npm。

#### 升级全局环境
1. 打开终端，检查全局软件包的版本情况：

    ```shell
    npm outdated -g
    ```

2. 上述命令将可供升级的软件包打印为表格，第一列为包名（package name），可能有红、黄两色标记；执行以下命令升级全局软件包：

    ```shell
    npm update -g
    ```

3. 完成后再次执行 `npm outdated -g` 检查全局版本情况，黄色软件包仍会被列出；手动升级黄色包至最新版（设包名为 `<package-name>`，latest 版本为 `<x.y.z>`）：

    ```shell
    npm install <package-name>@<x.y.z> -g
    ```

#### 升级发布工具
1. 在终端中，通过 `cd` 命令进入到[第 4 步][opguide-step4]所生成的文件夹；检查发布工具相关的软件包情况：

    ```shell
    npm outdated
    ```

2. 上述命令将可供升级的软件包打印为表格，第一列为包名（package name），有红、黄两色标记（部分「latest」版本号以 `git` 标记，后文另行说明）；执行以下命令升级软件包：

    ```shell
    npm update --save
    ```

3. 完成后再次执行 `npm outdated` 命令检查版本情况，黄色或含 `git` 标记的软件包仍会被列出（`git` 标记者可忽略）；手动升级黄色包至最新版（设包名为 `<package-name>`，latest 版本为 `<x.y.z>`）：

    ```shell
    npm install <package-name>@<x.y.z> --save
    ```

4. 清理旧版工具生成的网站数据及缓存，减少故障：

    ```shell
    hexo clean
    ```

#### 注意事项
- 留心 `npm` 命令尾部的 `-g` 和 `--save`，避免遗漏或混淆
- 真实的包名 `<package-name>` 或版本号 `<x.y.z>` 不含尖括号
- 删除本地代码仓库，按「[操作指南（二）](https://github.com/cnpolitics/radio/wiki/Operator-Guide-B)」重新安装，亦可直接获得最新版的发布工具

[opguide-step4]: https://github.com/cnpolitics/radio/wiki/Operator-Guide-B#%E7%AC%AC-4-%E6%AD%A5%E7%94%A8-sourcetree-%E4%B8%8B%E8%BD%BD%E6%92%AD%E5%AE%A2%E5%8F%91%E5%B8%83%E5%B7%A5%E5%85%B7

* * *

#### 相关指南
- [播客管理员操作指南（一）：环境搭建](https://github.com/cnpolitics/radio/wiki/Operator-Guide-A)
- [播客管理员操作指南（二）：发布工具](https://github.com/cnpolitics/radio/wiki/Operator-Guide-B)
- [播客管理员操作指南（三）：节目发布](https://github.com/cnpolitics/radio/wiki/Operator-Guide-C)
-  播客管理员操作指南（四）：工具升级
- [播客管理员操作指南（五）：协同工作](https://github.com/cnpolitics/radio/wiki/Operator-Guide-E)