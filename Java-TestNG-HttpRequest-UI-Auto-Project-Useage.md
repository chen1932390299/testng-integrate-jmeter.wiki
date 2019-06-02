# Java TestNG+HttpRequest+UI Auto Project Useage
1. 报告位置：Testngpro/target/surefire-reports/html/index.html
1. 日志：Testngpro\logs
1. Testngpro\src\test\java\http\chen\autocases 是接口的封装
1. Testngpro\src\test\java\com\chen\autocases 是UI的框架;
1. 有DbUtil是数据库查询增删改查封装，分mysql and oracle 两个utils
1. sshutils 是为连接linux执行shell 以及sftp 上传下载文件交互的
1. httputils 是接口get,post 的请求接口，以及muti文件上传下载接口

注意事项
1. 过Maven构建的项目，明明在pom.xml文件中引用了oracle的坐标信息，却还是提示"Missing artifact......"的错误信息，如下图所示：

1. 这是因为Oracle的ojdbc.jar不是开源的，所以maven的中央仓库里没有ojdbc.jar的坐标资源，只能通过命令手动向maven仓库安装。
1. 操作步骤一：
1.         根据对应的ojdbc版本，下载相关的驱动。如上图的<artifactId>坐标所示，应该下载ojdbc6版本的jar包。
1. 操作步骤二：

1.         把下载好的jar包放到本地的一个目录里，并在此目录中打开cmd窗口，输入以下命令

1.         mvn install:install-file -DgroupId=com.oracle -DartifactId=ojdbc6 -Dversion=12.1.0.2.0 -Dpackaging=jar -Dfile=ojdbc6.jar
注意：命令行中"-Dversion="后面的版本号必须与最上面的图中<version>坐标的版本号一致，本示例中都是12.1.0.2.0。
