# 项目成果
## 服务端（后端）
为提高项目的安全性和可维护性、减轻前端的计算压力和网络负载，我们采用前后端分离的设计模式，遵从高内聚、低耦合的设计宗旨，将计算部分和第三方 API 调用部分整合在后端，同时向前端暴露相应的接口以便前端进行调用。

后端采用 Node.js 进行开发，借助 Express 框架搭建 Web 服务，实现多点路线规划及周边查询功能功能。

> 代码仓库地址：https://github.com/PotatoChipsNinja/RoutePlanning-back-end
>
> 后端接口文档：https://github.com/PotatoChipsNinja/RoutePlanning-back-end/blob/master/README.md

后端主要文件结构如下：
```
.
├── app.js              // 程序入口，监听端口，处理请求
├── server.js           // 调用服务，产生日志
├── path.js             // 多点路径规划
├── around.js           // 周边查询
├── key                 // 第三方API Key
└── logs                // 日志文件
    ├── 20200124.log
    ├── 20200125.log
    ├── 20200126.log
    └── 20200127.log
```
接下来对服务端的核心部分作简要介绍。以下出现的代码仅作说明用，故只保留逻辑框架，具体实现省略。

### 请求处理部分
通过 `http.createServer` 和 `https.createServer` 方法分别建立 HTTP 和 HTTPS 服务并监听相应端口。

当收到 `GET` 请求时，通过 URL 对请求进行分流，调取对应的服务，并将结果以 `JSON` 的形式返回。代码的骨干逻辑大致如下：
``` JavaScript
app.get('/path', function (req, res) {
    try {
        result = pathServer(url.parse(req.url, true).query)
        res.send(result)
    } catch (err) {
        res.status(500).send('Internal Error')
    }
})

app.get('/around', function (req, res) {
    try {
        result = aroundServer(url.parse(req.url, true).query)
        res.send(result)
    } catch (err) {
        res.status(500).send('Internal Error')
    }
})
```

除此之外，该部分还具备日志查询服务和异常处理等功能。

### 使用缓存（Cache）进行加速
为缩短请求响应时间，提升用户体验，服务端使用 Redis 作为缓存系统，主要缓存两部分内容：“地点坐标”和“两点间距离和预计用时”。

当服务端需要进行查询时，首先检索该键是否存在于缓存之中。若命中，则直接获取其键值；若没有命中，则调用第三方地图 API 进行查询，随后将结果存入缓存。

每条缓存记录都具有生命周期，过期后将删除该条记录。缓存的替换策略采用 LRU，即最近最少使用算法。

#### 缓存地点坐标
- 以地名作为 `key`，经纬坐标作为 `value`
- 因为地点坐标不易发生变化，故每条记录设置的生命周期较长，从而提高缓存的命中率

#### 缓存两点间距离和预计用时
- 以地点坐标二元组作为 `key`，存放距离和预计用时的对象作为 `value`
- 由于路况变化频繁，两点间的预计用时容易随时间发生变化，故每条记录设置的生命周期较短，以保证记录的正确性

### 多点路径规划部分
首先以用户输入的地名作为关键字进行查询，确定地点坐标，将地点名称和坐标分别存入 `arrName` 和 `arrLoc` 数组。

进而通过最邻近点法求解 TSP，即旅行商问题。主要代码如下：
``` JavaScript
// 求解 TSP
last = 0
visited = [true]
for (let i = 1; i < arrName.length-1; i++) {
    visited[i] = false
}
// 最近邻点法
for (let i = 0; i < arrName.length-1; i++) {
    // 从ans[i]起
    dist = []
    dura = []
    for (let i = 0; i < arrLoc.length; i++) {
        if (visited[i]) {
            dist[i] = -1
            dura[i] = -1
        }
    }
    direction(params.method, arrLoc, last, city, dist, dura)

    if (i == arrName.length-2) {
        result.addPath(arrName[last], arrName[i+1], dist[i+1], dura[i+1])
    } else {
        selected = -1
        for (let j = 0; j < arrName.length-1; j++) {
            if (!visited[j] && dist[j] != -1) {
                if (selected == -1 || dura[j] < dura[selected]) {
                    selected = j
                }
            }
        }
        if (selected == -1) {
            result.route.path = []
            return result.toString()
        } else {
            result.addPath(arrName[last], arrName[selected], dist[selected], dura[selected])
            last = selected
            visited[selected] = true
        }
    }
}
```
其中调用的 `direction()` 函数原型为 `direction (method, arrLoc, index, city, dist, dura)`，功能是批量查询在 `method` 出行方式下 `arrLoc[index]` 地点到其他地点的距离和耗时，分别存入 `dist` 和 `dura` 数组。

最后将 `TSP` 的解格式化写入结果，并发送回客户端。

> 参考资料：
>
> [1] Node.js 文档：https://nodejs.org/docs/latest-v13.x/api/index.html
>
> [2] Express 文档：http://expressjs.com/en/4x/api.html
>
> [3] 高德开放平台文档：https://lbs.amap.com/api/webservice/summary/
