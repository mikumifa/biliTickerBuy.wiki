### 构建和运行 Docker 镜像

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
docker build -t biliTickerBuy .
```

运行 Docker 容器（自行修改端口号）：

```
docker run -d -p 7890:7890 biliTickerBuy
```

