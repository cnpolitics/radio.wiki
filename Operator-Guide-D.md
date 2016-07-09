## 播客管理员操作指南（四）：工具升级
播客发布工具由 Hexo 驱动，软件源代码由一系列 package（软件包）构成。版本管理主要基于 npm 和 Git。

1. 在终端中，通过 `cd` 命令进入到[第 4 步][opguide-step4]所生成的文件夹
2. 检查软件包的版本情况：

    ```shell
    npm outdated
    ```

3. 上述命令将列出所有可供升级的软件包，第一列为软件包的名称（package name）；红色表示建议升级，黄色表示可供升级；部分软件包的「latest」版本号以 `git` 标记，后文另行说明
4. 升级所有软件包：

    ```shell
    npm update --save
    ```

5. 完成后再次执行 `npm outdated` 命令检查版本情况，黄色或含 `git` 标记的软件包仍会被列出；`git` 标记者可忽略
6. 手动升级黄色标记的软件包到最新版（设包名为 `<package-name>`，latest 版本为 `<x.y.z>`）：

    ```shell
    npm <package-name>@<x.y.z> --save
    ```

#### 注意事项
- 留心 `npm` 命令尾部的 `--save`
- 真实的包名 `<package-name>` 或版本号 `<x.y.z>` 不含尖括号

[opguide-step4]: https://github.com/cnpolitics/radio/wiki/Operator-Guide-B#%E7%AC%AC-4-%E6%AD%A5%E7%94%A8-sourcetree-%E4%B8%8B%E8%BD%BD%E6%92%AD%E5%AE%A2%E5%8F%91%E5%B8%83%E5%B7%A5%E5%85%B7

* * *

#### 相关指南
- [播客管理员操作指南（一）：环境搭建](https://github.com/cnpolitics/radio/wiki/Operator-Guide-A)
- [播客管理员操作指南（二）：发布工具](https://github.com/cnpolitics/radio/wiki/Operator-Guide-B)
- [播客管理员操作指南（三）：节目发布](https://github.com/cnpolitics/radio/wiki/Operator-Guide-C)