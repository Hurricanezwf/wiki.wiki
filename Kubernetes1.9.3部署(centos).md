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

### 2. 添加kubernetev1.9.3的yum源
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


