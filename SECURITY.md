# 安全策略

安全修复面向默认分支。报告时请注明 package.json 中的版本和提交 SHA。未修复漏洞请通过 GitHub 的 Private Vulnerability Reporting（若启用）或 通过维护者已公布的私密渠道联系，不要先发公开 Issue。

MCP 通过 stdio，AutoCAD 插件通过本机 Windows named pipe；不要将管道代理到公网。不要为方便安装全局关闭 AutoCAD 安全加载。报告中避免包含客户图纸、访问令牌、用户目录和个人信息。
