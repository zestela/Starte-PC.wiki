# 观星记开发文档

感谢您参与观星记开发！观星记始终秉承开放开源共享的态度，希望与大家共同分享我们的源代码与API。我们会根据自身的策略，逐步公开我们的源码、API及其使用指导。

## 技术基底

观星记Starte PC是一款基于Electron的软件，目前仅提供Windows版，这是因为一键设置壁纸功能仅支持Windows端。从[0.4.0版本](https://github.com/zestela/Starte-PC/releases/tag/v0.4.0)开始，观星记使用的各依赖项的版本如下：

- Node.js：v18.18.0
- npm：9.8.1
- Electron：21.3.3
- Electron Builder：23.6.0
- axios：1.2.2
- form-data：4.0.0
- node-machine-id：1.1.12
- v8-compile-cache：2.3.0

> 其中，Node.js和npm是最基础的依赖项，Electron和Electron Builder是开发依赖项（devDependencies），剩余的是生产依赖项（dependencies）。

