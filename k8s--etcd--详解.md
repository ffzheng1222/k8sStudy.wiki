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
![image](https://github.com/ffzheng1222/k8sStudy/assets/31085606/03a9dbfd-ce78-449c-9939-7f42a3776425)

## 理解raft协议
http://thesecretlivesofdata.com/raft/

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



## 添加新节点到etcd集群

```sh
ETCDCTL_API=3 etcdctl --endpoints=192.168.255.10:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key member add ${etcd_name} --peer-urls=https://${etcd_name}:2380

显示下列结果:
Member 2be1eb8f84b7f63e added to cluster ef37ad9dc622a7c4
```



## 检查etcd集群节点的健康状况

```sh
ETCDCTL_API=3 etcdctl --endpoints=192.168.255.10:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key  endpoint health

显示下列结果:
192.168.255.10:2379 is healthy: successfully committed proposal: took = 724.457µs
```



## 查询k8s etcd集群中数据的方法

```shell
ETCDCTL_API=3 etcdctl --endpoints=192.168.255.10:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key    get /  --prefix  --keys-only | grep pod

显示下列结果:
/registry/pods/kube-system/coredns-7f89b7bc75-bmxbq
/registry/pods/kube-system/etcd-192.168.255.10
/registry/pods/kube-system/kube-apiserver-192.168.255.10
/registry/pods/kube-system/kube-controller-manager-192.168.255.10
/registry/pods/kube-system/kube-flannel-ds-2jzld
/registry/pods/kube-system/kube-proxy-ghsvp
/registry/pods/kube-system/kube-scheduler-192.168.255.10
/registry/podsecuritypolicy/psp.flannel.unprivileged
...

========================================================================================================
ETCDCTL_API=3 etcdctl --endpoints=192.168.255.10:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key  get /registry/pods/kube-system/kube-proxy-ghsvp

显示下列结果:
etcd集群中这个key(/registry/pods/kube-system/kube-proxy-ghsvp) 对应的value值，信息是protocol buffer序列化后的数据

```



## etcd集群内置快照 &数据恢复

```sh
ETCDCTL_API=3 etcdctl --endpoints=192.168.255.10:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save snapshotdb

显示下列结果:
Snapshot saved at snapshotdb

========================================================================================================
ETCDCTL_API=3 etcdctl --write-out=table snapshot status snapshotdb
显示下列结果:
+----------+----------+------------+------------+
|   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
+----------+----------+------------+------------+
| 3d7ecaf7 |   288023 |       1047 |      18 MB |
+----------+----------+------------+------------+

# etcd 数据恢复方法
1. 清理停止etcd进程
	ps -aux |grep  etcd | awk '{print $2}' |xargs kill  
   如果是k8s 起来的etcd容器，mv /etc/kubernetes/manifests/etcd.yaml  /etc/kubernetes/etcd.yaml (看节点需求恢复)

2. 将原存储etcd的数据目录备份
	mv /var/lib/etcd  /var/lib/etcd_bak


3. 恢复原etcd集群元数据
export  ETCDCTL_API=3 && etcdctl  snapshot restore  /var/lib/etcd_bak/member/snap/db   --name=k8s-master  --data-dir=/var/lib/etcd   --initial-cluster=k8s-master=https://192.168.255.10:2380  --initial-advertise-peer-urls=https://192.168.255.10:2380    --skip-hash-check  


```



## k8s 两地三中心的IDC，etcd集群应用

### etcd集群高可用的最佳实践

```
在 Kubernetes (k8s) 中，"两地三中心"是指在不同地理位置建立三个数据中心（IDC），并将它们连接起来以实现高可用性和容灾。"etcd" 是一个用于存储 Kubernetes 集群的关键数据的分布式键值存储系统。

以下是 etcd 高可用的最佳实践：

1. 多主节点部署：为了确保 etcd 的高可用性，建议在每个数据中心都部署多个 etcd 主节点。这样即使某个数据中心发生故障，其他数据中心的 etcd 节点仍然可以提供服务。

2. 使用 TLS 加密：在 etcd 集群中启用 TLS 加密可以增强安全性。通过配置双向认证和使用有效的证书，可以防止未经授权的访问和中间人攻击。

3. 使用专用网络：将 etcd 节点放置在专用网络中，限制对 etcd 端口的访问。这可以减少潜在的网络攻击和数据泄露风险。

4. 定期备份和监控：定期备份 etcd 数据，并确保备份的完整性。同时，实时监控 etcd 集群的健康状态和性能指标，及时发现并解决问题。

5. 跨数据中心复制：为了保证数据的一致性，在不同数据中心的 etcd 集群之间设置跨数据中心复制。这可以保证即使在数据中心故障时，数据也可以在其他数据中心进行恢复。

6. 使用自动化工具：为了简化 etcd 的部署和维护，可以使用自动化工具如 Kubernetes Operator 来管理 etcd 集群。这些工具可以提供自动扩展、备份和恢复等功能。

值得注意的是，etcd 高可用的最佳实践可能会因环境和需求而有所不同。因此，在实施时应根据自身情况进行适当的调整和配置。
```

### etcd 高可用的最佳实践，多少个peer最合适

```
在Kubernetes集群中实现两地三中心（2DC/3DC）的架构，确保etcd的高可用性是一个重要的考虑因素。以下是etcd高可用性的最佳实践和关于peer数量的建议：

1. 多副本：为了实现高可用性，至少需要部署一个etcd集群中的多个副本。在2DC/3DC架构中，每个数据中心都应该有自己的etcd副本集群。

2. 跨数据中心复制：为了确保数据的一致性和可用性，需要设置etcd集群之间的跨数据中心复制。这样可以在一个数据中心发生故障时，其他数据中心的etcd集群可以继续提供服务。

3. 集群规模：关于peer数量的最佳实践会根据具体的需求而变化。一般来说，每个etcd集群中的peer数量应该为奇数，以确保在出现网络分区或节点故障时仍然能够进行领导者选举。
	对于2DC架构，每个数据中心的etcd集群可以配置3个或5个peer。
	对于3DC架构，每个数据中心的etcd集群可以配置3个peer。

此外，还需要考虑etcd集群的资源消耗和性能。过多的peer数量可能导致额外的资源开销和复杂性，因此最合适的peer数量应该在满足高可用性需求的前提下，根据实际情况进行权衡。
```



## etcd集群数据读写流程

### etcd 高可用集群，读操作的具体流程

```
在etcd中，每个节点都具有相同的数据副本，并且可以独立地处理读请求。当一个读取请求到达etcd集群中的任何节点时，该节点会立即处理该请求并返回响应。这个机制称为分布式一致性和高可用性。因此，当读请求被peer节点接收时，它将在该节点上进行处理，而不是被重新转发给leader节点处理。这样可以提高系统的吞吐量和响应速度，并减轻leader节点的负载压力。


```
