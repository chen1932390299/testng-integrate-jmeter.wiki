# Java TestNG+HttpRequest+UI Auto Project Useage
1. 报告位置：Testngpro/target/surefire-reports/html/index.html
1. 日志：Testngpro\logs
1. Testngpro\src\test\java\http\chen\autocases 是接口的封装
1. Testngpro\src\test\java\com\chen\autocases 是UI的框架;
1. 有DbUtil是数据库查询增删改查封装，分mysql and oracle 两个utils
1. sshutils 是为连接linux执行shell 以及sftp 上传下载文件交互的
1. httputils 是接口get,post 的请求接口，以及muti文件上传下载接口