## &para;  准备

> ### Docker安装

参照[文档](https://docs.docker.com/install/linux/docker-ce/centos/)安装docker(v1.10以上版本)

> #### 问题解决
``` Go
issue: 如何免root操作docker?
> 添加docker用户组: sudo groupadd docker
> 将需要的用户加入docker用户组: sudo usermod -aG docker ${USER}
> 重启docker: systemctl restart docker
> 查看/var/run/docker.sock这个文件的用户组是否已经变成了docker
> 重新登陆会话, 即可免root操作docker
```


