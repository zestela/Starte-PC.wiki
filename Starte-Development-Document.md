# 观星记开发文档

感谢您参与观星记开发！观星记始终秉承开放开源共享的态度，希望与大家共同分享我们的源代码与API。我们会根据自身的策略，逐步公开我们的源码、API及其使用指导。

## 技术基底

观星记Starte PC是一款基于Electron的软件，目前仅提供Windows版，这是因为一键设置壁纸功能仅支持Windows端。从[0.4.0版本](https://github.com/zestela/Starte-PC/releases/tag/v0.4.0)开始，观星记使用的各依赖项的版本如下：

| 依赖项 | 版本 |
| ----------- | ----------- |
| node.js      | `18.18.0`      |
| npm   | `9.8.1` |
| electron   | `21.3.3` |
| electron-builder   | `23.6.0` |
| axios   | `1.2.2` |
| form-data   | `4.0.0` |
| node-machine-id   | `1.1.12` |
| v8-compile-cache   | `2.3.0` |


开发者可以于node.js官网下载node.js并根据互联网上的指导安装并配置node.js和npm环境，然后clone本仓库的源代码到本地，在解压的目录下运行`npm install`以安装所有需要的依赖项。

这里推荐使用cnpm而非npm，防止证书过期的风险。观星记开发过程中还使用了pnpm。在接下来的文档中，我们一律使用pnpm，但使用cnpm或npm也不会造成过大的不良影响，这取决于开发者的喜好。

## 版本号命名

从v0.4.1版本开始，观星记采取新的版本号命名方式：

- 所有版本号均以v开头
- 主版本号：主要用于标识软件整体重写或不向后兼容的改变。当软件有重大变更时，主版本号递增，次版本和修订号清零。例如，从版本号1.9.1升级到2.0.0
- 次版本号：用于标识功能更新或增加功能。主版本号不变，次版本号递增，修订号清零。例如，从版本号1.5.1升级到1.6.0
- 修订号：用于标识Bug修复发布。主版本号和次版本号不变，修订号递增。例如，从版本号1.5.0升级到1.5.1

今后不再在版本号中标注“beta”字样和发布日期，也不标注构建次数、送测版本号等。

## API

由于discoverse.space已经更名为zestela，原域名也早已到期，因此0.4.0版本前的所有API均不可使用。由于观星记所使用的图片均来自互联网，秉承着互联网开放共享自由的原则，观星记愿意并且应当公开自己的API，并认为这才是真正的共享精神、互联网精神。从0.4.0版本开始，观星记使用的所有API如下，其中`{id}`是自然数：

- 获取today图片：`https://api.zestela.co/new-mainpage/get-mainpage.php`
- 获取往日图片：`https://api.zestela.co/new-mainpage/get-mainpage-history-list.php`
- 根据id获取图片：`https://api.zestela.co/new-mainpage/get-photo-title-describe-links.php?id={id}`
- 获取观星句子：`https://api.zestela.co/new-book/get-book-sentence-list.php`
- 获取沧溟文章列表：`https://api.zestela.co/vicissitudes/vicissitudes.php`
- 根据id获取沧溟文章详情：`https://api.zestela.co/vicissitudes/get-vici-by-id.php?id={id}`
- 获取最新版本：`https://api.zestela.co/banben.json`

除了以上的公开授权API以外，开发者不得使用源代码中没有公开授权的其他API。根据[观星记许可协议](https://zestela.co/starte-agreement)，使用源代码中未公开授权的API从事破坏观星记后端服务的行为严重违反规则的，观星记保留一切维护自身合法权益的权利。