# k8s  etcd  详解

## etcd的组成部分

```
http server/grpc server:
	主要处理client的操作请求以及节点之间的数据同步和心跳保持

raft状态机:
	通过raft一致性协议的实现来保证api server的命令具体实现
	
wal存储:
	负责具体的数据保持存储操作
	entry: 负责实际的日志数据存储
	snapsort: 是对日志数据的状态存储以防止过多的数据存在
```



## 查询当前etcd集群中的所有节点: 

```sh
ETCDCTL_API=3 etcdctl --endpoints=192.168.255.10:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key member list

显示下列结果: 
8e26ead5138d3770, started, 192.168.255.10, https://192.168.255.10:2380, https://192.168.255.10:2379
```



## 移除etcd集群异常的节点

```sh
ETCDCTL_API=3 etcdctl --endpoints=192.168.255.10:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key member remove 8e26ead5138d3770

显示下列结果:
Removed member 8e26ead5138d3770 from cluster
```

