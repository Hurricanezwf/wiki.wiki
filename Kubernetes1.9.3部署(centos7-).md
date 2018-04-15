## &para;  准备

### 1. Docker安装

参照[文档](https://docs.docker.com/install/linux/docker-ce/centos/)安装docker(推荐安装v1.12)

> #### 问题解决
``` Go
issue: 如何免root操作docker?
> 添加docker用户组: sudo groupadd docker
> 将需要的用户加入docker用户组: sudo usermod -aG docker ${USER}
> 重启docker: systemctl restart docker
> 查看/var/run/docker.sock这个文件的用户组是否已经变成了docker
> 重新登陆会话, 即可免root操作docker
```

### 2. 准备好所有需要的镜像
* 由于众所周知的缘故，这里需要提前下载好过程中需要的所有镜像并导入到<**所有结点**>的docker中。
* overlay网络部分我这里选择了flannel
```Go
REPOSITORY                                               TAG                 IMAGE ID            CREATED             SIZE
gcr.io/google_containers/kube-apiserver-amd64            v1.9.3              360d55f91cbf        2 months ago        210 MB
gcr.io/google_containers/kube-scheduler-amd64            v1.9.3              d3534b539b76        2 months ago        62.7 MB
gcr.io/google_containers/kube-controller-manager-amd64   v1.9.3              83dbda6ee810        2 months ago        138 MB
gcr.io/google_containers/kube-proxy-amd64                v1.9.3              35fdc6da5fd8        2 months ago        109 MB
gcr.io/google_containers/etcd-amd64                      3.1.11              0290d839651d        4 months ago        34.6 MB
gcr.io/google_containers/k8s-dns-sidecar-amd64           1.14.7              db76ee297b85        5 months ago        42 MB
gcr.io/google_containers/k8s-dns-kube-dns-amd64          1.14.7              5d049a8c4eec        5 months ago        50.3 MB
gcr.io/google_containers/k8s-dns-dnsmasq-nanny-amd64     1.14.7              5feec37454f4        5 months ago        41 MB
gcr.io/google_containers/pause-amd64                     3.0                 99e59f495ffa        23 months ago       747 kB
quay.io/coreos/etcd                                      v3.1.10             47bb9dd99916        9 months ago        34.6 MB
quay.io/coreos/flannel                                   v0.9.1-amd64        2b736d06ca4c        4 months ago        51.31 MB
```
> #### 答疑
```Go
issue: 为什么你知道需要准备这些镜像？
> kubeadm init过程中必要的镜像在官方文档中已经给出了https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/
> 对于安装overlay网络需要的镜像，可以下载对应的yaml文件，在其中找image字段对应的配置
```

```Go
issue: 镜像从那里获取？
> 方式1: 从https://dev.aliyun.com/search.html?spm=5176.100208.8.1.NpI1pH搜索pull下来并重新打tag
> 方式2: 从我打包好的地址获取(待补充)
```


### 3. 添加kubernetev1.9.3的yum源
这里默认采用64bit系统, 如果需要其他架构或者是其他版本的，可以从这里找https://cbs.centos.org/repos/
```Go
cat > /etc/yum.repos.d/k8s-v1.9.repo << EOF
[k8s-v1.9]
name=k8s-1.9
baseurl=https://cbs.centos.org/repos/virt7-kubernetes-19-release/x86_64/os/
enabled=1
gpgcheck=0
repo_gpgcheck=0
EOF
yum makecache
```


### 4. 操作系统设置
**必须保证在每次kubeadm init之前，下面设置始终满足** \
主要包含：
* 关闭防火墙
* 关闭selinux
* 关闭swap内存功能
```Go
systemctl stop firewalld
setenforce 0
swapoff -a
```



