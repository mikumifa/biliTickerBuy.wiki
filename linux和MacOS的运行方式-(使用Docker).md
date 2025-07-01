### linux和MacOS的运行方式

前提：
- 请确保您至少知道如何下载[DockerDesktop](https://www.docker.com/)
- 请确保您拥有一个VNC客户端并清楚如何链接VNC
如果您不清楚我在说什么，请按照以下指示：

> 登录方式请参考 [浏览器驱动安装出问题的解决方式](https://github.com/mikumifa/biliTickerBuy/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E9%A9%B1%E5%8A%A8%E5%AE%89%E8%A3%85%E5%87%BA%E9%97%AE%E9%A2%98%E7%9A%84%E8%A7%A3%E5%86%B3%E6%96%B9%E5%BC%8F)

克隆项目

```
git clone https://github.com/mikumifa/biliTickerBuy.git
```

到项目中

```
cd biliTickerBuy
```

构建 Docker 镜像：

```
docker build -t koishiii/bilitickerbuy . 
```

运行 Docker 容器（自行修改端口号）：

```
docker run -p 7860-7889:7860-7889 -p 5900:5900 --name bilitickerbuy koishiii/bilitickerbuy  
```