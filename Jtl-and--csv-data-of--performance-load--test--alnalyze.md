# Jmeter --help:
    _    ____   _    ____ _   _ _____       _ __  __ _____ _____ _____ ____     
   / \  |  _ \ / \  / ___| | | | ____|     | |  \/  | ____|_   _| ____|  _ \   
  / _ \ | |_) / _ \| |   | |_| |  _|    _  | | |\/| |  _|   | | |  _| | |_) | 
 / ___ \|  __/ ___ \ |___|  _  | |___  | |_| | |  | | |___  | | | |___|  _ <  
/_/   \_\_| /_/   \_\____|_| |_|_____|  \___/|_|  |_|_____| |_| |_____|_| \_\ 3.3 r1808647  

Copyright (c) 1999-2017 The Apache Software Foundation


To list all command line options, open a command prompt and type:

jmeter.bat(Windows)/jmeter.sh(Linux) -?

--------------------------------------------------

To run Apache JMeter in GUI mode, open a command prompt and type:

jmeter.bat(Windows)/jmeter.sh(Linux) [-p property-file]

--------------------------------------------------

To run Apache JMeter in NON_GUI mode:
Open a command prompt (or Unix shell) and type:

jmeter.bat(Windows)/jmeter.sh(Linux) -n -t test-file [-p property-file] [-l results-file] [-j log-file]

--------------------------------------------------

To run Apache JMeter in NON_GUI mode and generate a report at end :
Open a command prompt (or Unix shell) and type:

jmeter.bat(Windows)/jmeter.sh(Linux) -n -t test-file [-p property-file] [-l results-file] [-j log-file] -e -o [Path to output folder]

--------------------------------------------------
To generate a Report from existing CSV file:
Open a command prompt (or Unix shell) and type:

jmeter.bat(Windows)/jmeter.sh(Linux) -g [csv results file] -o [path to output folder (empty or not existing)]

--------------------------------------------------

To tell Apache JMeter to use a proxy server:
Open a command prompt and type:

jmeter.bat(Windows)/jmeter.sh(Linux) -H [your.proxy.server] -P [your proxy server port]

---------------------------------------------------

To run Apache JMeter in server mode:
Open a command prompt and type:

jmeter-server.bat(Windows)/jmeter-server(Linux)

---------------------------------------------------









# Jmeter的jtl文件转换HTML报告
# 1.jmeter3.0 以上如何生成HTML报告
1. 修改配置文件

jmeter.save.saveservice.bytes = true  
# Only available with HttpClient4  
#jmeter.save.saveservice.sent_bytes=true  
jmeter.save.saveservice.label = true  
jmeter.save.saveservice.latency = true  
jmeter.save.saveservice.response_code = true  
jmeter.save.saveservice.response_message = true  
jmeter.save.saveservice.successful = true  
jmeter.save.saveservice.thread_counts = true  
jmeter.save.saveservice.thread_name = true  
jmeter.save.saveservice.time = true  
jmeter.save.saveservice.connect_time = true  
在\bin\jmeter.properties文件中做如下修改，将注释符去掉
1. cmd，进入DOS命令窗口；
2. 进入jmeter bin目录： 执行这个命令就可以生成 以output命名的文件，里面有html的报告。
3. 执行命令：先执行 jmeter -n -t test.jmx -l test.jtl，然后执行 jmeter -g test.jtl -e -o ./output  如下：
注意：jtl文件必须是空的，不然会报错。
    在JMeter的bin目录中找到jmeter.properties;
    将文件中#jmeter.save.saveservice.output_format=csv改为jmeter.save.saveservice.output_format=xml
    注意：去掉前面的#号，后面的xml要小写。 

我们知道命令行的方式执行完成jmeter后，会生成jtl文件，里面打开后就是一行行的测试结果，

 <httpSample t="1" lt="1" ts="1450684950333" s="true" lb="app.testdelay" rc="200" rm="OK" tn="appdelay-3000g3m 1-1" dt="" by="2265"/>

t表示从请求开始到响应结束的时间
lt表示整个的空闲时间
ts表示访问的时刻
s表示返回的结果true表示成功，false表示失败
lb表示标题
rc表示返回的响应码
rm表示响应信息
tn表示线程的名字“1-138”表示第1个线程组的第138个线程。
dt表示响应的文件类型
by表示请求和响应的字节数
  

即便知道每个代表的含义，但是我们肉眼还是难以直观的看到性能如何，所以我们可以将jtl文件进行转换，转成肉眼能够直观看懂的图表、csv等形式，下面讲解jtl文件转换的几种方式：(jmeter系列博文用的例子都是并发测试百度接口，由于百度本身机制不允许短时间并发访问所以看到我的结果都是失败的，这里做下说明，各位真实测试使用自己的jmx脚本的时候一般不会如此)

1：命令行模式将jtl转成测试图表-注意此方法只使用jmeter3.0以后版本

第一种：在测试过程中将jtl转成测试报告(在jmeter的bin目录下执行)
./jmeter -n -t baidu_requests_results.jmx -r -l baidu_requests_results.jtl -e -o /home/tester/apache-jmeter-3.0/resultReport

参数说明：

    -n : 非GUI 模式执行JMeter
    -t : 执行测试文件所在的位置及文件名
    -r : 远程将所有agent启动用在分布式测试场景下，不是分布式测试只是单点就不需要-r
    -l : 指定生成测试结果的保存文件， jtl 文件格式
    -e : 测试结束后，生成测试报告
    -o : 指定测试报告的存放位置
    -o 指定的文件及文件夹，必须不存在 ，否则执行会失败，对应上面的命令就是resultReport文件夹必须不存在否则报错
 
如上命令执行，可以看到控制台开始打印数据了

运行完成后，可以在指定的目录下看到生成结果文件夹/home/tester/apache-jmeter-3.0/resultReport

我们可以将该文件夹下载到本地windows机器，然后用浏览器打开index.html文件就能看到报告内容了
首页Dashboard:
解释：
file：文件名
start time：开始时间
end time：结束时间
filter for display：过滤器
APDEX(Application performance Index)：应用程序性能指标，计算每笔交易APDEX的容忍和满足阈值基于可配置的值，范围在 0-1 之间，1表示达到所有用户均满意
T(Toleration threshold)：容忍或满意阈值
F(Frustration threshold)：失败阈值
requests summary中KO指失败率，OK指成功率
 
首页Dashboard:页面滚动条往下拉：

解释：
statistics：数据分析， 基本将 Summary Report 和 Aggrerate Report 的结果合并，含义分别为：
请求名称、请求数目、失败请求数目、错误率(本次测试中出现错误的请求的数量/请求的总数)、90%用户响应时间、95%用户响应时间、99%用户响应时间、吞吐量(吞吐量——默认情况下表示每秒完成的请求数Request per Second，当使用了 Transaction Controller 时，也可以表示类似 LoadRunner 的 Transaction per Second 数)、Kb/sec(每秒从服务器端接收到的数据量，相当于LoadRunner中的Throughput/Sec)、最小响应时间、最大响应时间
 
errors：错误情况，依据不同的错误类型，将所有错误结果展示
 
Chart-Over Time-Response Times Over Time：随着时间推移响应时间变化趋势图

可以看到历时3分钟，响应时间由0.334ms慢慢下滑到0.225ms
 
Chart-Over Time-Bytes Throughput Over Time：随着时间推移每秒接收和请求字节数变化趋势图，蓝色为每秒发送字节数，黄色为每秒接收字节数：

 
Chart-Over Time-Latencies Over Time：随着时间推移平均响应延时趋势图，记录客户端发送请求完成后，服务器端返回请求之前这段时间

由于我测试用的并发请求，请求都被拒绝了，并没有收到从服务端返回的请求，所以这里看到一条0的线
以上就是over time栏的所有图表，除了over time还有throuput和response times栏
# Throughput栏包括：
hits per second：每秒点击率
codes per second：每秒状态码数量
Transactions per second：每秒事务量
Response Time Vs Request: 响应时间点请求的 成功/失败 数
Latency Vs Request: 延迟时间点请求的 成功/失败
# response times栏包括：
Response Time Percentiles: 响应时间百分比
Active Threads Over Time: 随着时间推移活跃线程数
Time Vs Threads: 测试过程中的线程数时续图
Response Time Distribution: 响应时间分布

## 第二种：使用之前的测试结果，生成测试报告
./jmeter -g baidu_requests_results.jtl -e -o /home/tester/apache-jmeter-3.0/resultReport

-g : 指定已存在的测试结果文件
-e ：测试结果后，生成测试报告
-o : 指定测试报告的存放位置
-o 指定的文件及文件夹，必须 不存在 ，否则执行会失败
 第一种和第二种其实最终都依赖生成的jtl文件，将jtl文件生成测试报告。双击测试报告中的index.html文件即可查看报告内容

 

## 插件模式将jtl转成测试图表
## 第三种：利用GUI页面图形化展示jtl文件数据
下载插件JMeterPlugins-Extras.jar、CMDRunner.jar、JMeterPlugins-Standard.jar放到本地windows机器的jmeter的lib/ext目录下，插件可以去官网下载，这里我也给出我的插件地址(只需解压缩拷贝其中lib包下的jar文件到lib/ext目录下即可)：
在windows机器上需要安装jmeter，下载的插件放在jmeter安装目录的lib/ext目录下，然后去bin目录下双击jmeter.bat打开jmeter的gui页面
在线程组下面添加你想要的监听器，然后点击监听器页面的浏览按钮，选择你想浏览的jtl文件，等待一会，就能出现你想要的图形报告
以jp@gc - Bytes Throughput Over Time为例：
第一步：添加该监听器，当我们把下载的jar包放到lib/ext下面然后重启jmeter后，监听器中就会多出很多的扩展监听插件，选择你关注的结果插件即可
第二步：选择你要浏览的jtl文件，监听器添加成功后，在监听器页面都会有一个浏览按钮，点击浏览按钮找到并选择你要看的jtl文件

第三步：点击打开后，等待一会，就能在相应的监听器页面看到你想要看到的结果了

如果你还想要看其他的数据比如聚合报告，吞吐量，响应时间等等一切你关心的数据，按上面的3个步骤走一遍就行

## 第四种：利用CMDRunner.jar插件用命令行的方式将jtl转成想要的png或者csv形式，
这个方式比3的好处在于3利用gui页面有时jtl文件数据量很大可能要等很久
首先进入lib\ext目录下，然后去执行响应的命令

cd F:\apache-jmeter-3.0\apache-jmeter-3.0\lib\ext

java -jar CMDRunner.jar  --tool Reporter --generate-png baidu_ThreadsStateOverTime.png --input-jtl baidu_requests_results.jtl --plugin-type   TransactionsPerSecond

cmd运行上面的命令，结果在lib\ext目录下可以看到生成了一个baidu_ThreadsStateOverTime.png图片：


# usergroup discuss：https://www.cnblogs.com/fcc-123/p/10666052.html



