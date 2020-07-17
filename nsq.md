


# nsq:

- 消息队列
- nsq 最初是由 bitly 公司开源出来的一款简单易用的分布式消息中间件，它可用于大规模系统中的实时消息服务，并且每天能够处理数亿级别的消息。
- https://github.com/nsqio/nsq
- dockerfile: https://github.com/nsqio/nsq/blob/master/Dockerfile

## 用户案例: 

- 头条
- 有赞


## 有赞版本: 

- https://github.com/youzan/nsq
- docker: https://github.com/youzan/nsq/blob/master/Dockerfile

## 架构特征: 

- nsqd是nsq里面保存数据的服务

## install: 

- https://nsq.io/deployment/docker.html
- docker-compose 部署

### admin 管理后台: 

- http://localhost:14171/nodes
- `4171` 端口映射


### 部署成功测试: 

- `4161` 端口映射的宿主机端口. 

```
# 服务验证:
test.nsq:
	#  container port 4161 端口映射
	curl http://127.0.0.1:14161/ping

```

### ref: 

- [docker 搭建nsq集群](https://studygolang.com/articles/26791)
- [nsq消息队列部署以及使用](https://www.jianshu.com/p/517d45038950)


## admin ui: 

- 非常简陋, 只是集群的状态展示.



