### linux和MacOS的运行方式

#### 前提：
- 请确保您拥有[DockerDesktop](https://www.docker.com/)。

如果您不清楚我在说什么，请按照以下指示：
- 打开[Docker官网](https://www.docker.com/)下载[DockerDesktop](https://www.docker.com/)，并打开软件。

#### 步骤

1. 打开终端

2. 克隆项目

```
git clone https://github.com/mikumifa/biliTickerBuy.git
```

3. cd到项目中

```
cd biliTickerBuy
```

> ⚠️ 确保您已经打开下载好的DockerDesktop软件 ⚠️

4. 回到终端

5. 构建 Docker 镜像：

```
docker build -t koishiii/bilitickerbuy . 
```

6. 运行 Docker 容器：

```
docker run -p 7860-7889:7860-7889 -p 5900:5900 --name bilitickerbuy koishiii/bilitickerbuy  
```

当您看到您的终端出现
```shell
xx年xx月xx日 xx时xx分xx秒 INFO Set uid to user 0 succeeded
xx年xx月xx日 xx时xx分xx秒 INFO supervisord started with pid 1
xx年xx月xx日 xx时xx分xx秒 INFO spawned: 'xvfb' with pid 7
xx年xx月xx日 xx时xx分xx秒 INFO spawned: 'fluxbox' with pid 8
xx年xx月xx日 xx时xx分xx秒 INFO spawned: 'x11vnc' with pid 9
xx年xx月xx日 xx时xx分xx秒 INFO spawned: 'app' with pid 10
xx年xx月xx日 xx时xx分xx秒 INFO reaped unknown pid 36 (exit status 127)
xx年xx月xx日 xx时xx分xx秒 INFO success: xvfb entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
xx年xx月xx日 xx时xx分xx秒 INFO success: fluxbox entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
xx年xx月xx日 xx时xx分xx秒 INFO success: app entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
xx年xx月xx日 xx时xx分xx秒 INFO success: x11vnc entered RUNNING state, process has stayed up for > than 5 seconds (startsecs)
```
之类的输出时，恭喜您，您成功打开了应用。

7. 现在，请打开您的浏览器，进入[http://localhost:7860/](http://localhost:7860/)

> ⚠️ 注意，当您同时运行多个此项目时，端口号将会依次加一（如打开两个一个端口号会是[7860](http://localhost:7860/)，另一个则是[7861](http://localhost:7861/)） ⚠️

8. 点击备用登录入口
<img width="1208" alt="截屏2025-07-01 14 08 07" src="https://github.com/user-attachments/assets/333901a0-b7a1-49c6-8f94-8ea5f870af24" />

9. 下载转换的数据

点击转换

<img width="923" alt="截屏2025-07-01 14 10 51" src="https://github.com/user-attachments/assets/9329974d-4876-4606-abf7-f3561335186c" />

下载转换的数据后回到[http://localhost:7860/](http://localhost:7860/)

10. 点击导入并登录

MacOS/Linux/Docker特殊的部分到此完结，更多教程请前往：https://n1x87b5cqay.feishu.cn/wiki/Eg4xwt3Dbiah02k1WqOcVk2YnMd

不推荐的方式：
<details>
<summary>使用VNC扫码登录</summary>

前提：
- 请确保您拥有一个VNC客户端并清楚如何链接VNC。

> 如果您不清楚我在说什么，请不要继续进行！！！！！使用推荐的方式！！！！

确保您现在使用docker成功运行了项目

现在，打开[RealVNC](https://www.realvnc.com/en/connect/download/viewer/)并创建一个新的VNC链接，地址填入[localhost:5900](localhost:5900)，没有密码，链接后照常点击登录，您会在VNC客户端上看到弹出的浏览器和二维码。

</details>