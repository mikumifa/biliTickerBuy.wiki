### linux和MacOS的运行方式

> 没有办法使用浏览器登录所以
> 登录方式请参考 [[浏览器驱动安装出问题的解决方式 · mikumifa/biliTickerBuy Wiki (github.com)](https://github.com/mikumifa/biliTickerBuy/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E9%A9%B1%E5%8A%A8%E5%AE%89%E8%A3%85%E5%87%BA%E9%97%AE%E9%A2%98%E7%9A%84%E8%A7%A3%E5%86%B3%E6%96%B9%E5%BC%8F)](https://github.com/mikumifa/biliTickerBuy/wiki/浏览器驱动安装出问题的解决方式)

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
docker build -t bilitickerbuy .
```

运行 Docker 容器（自行修改端口号）：

```
docker run -d -p 7860:7860 --name bilitickerbuy_container bilitickerbuy
```