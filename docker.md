### **&sect; image，container，layer的关系**
&emsp; image是一个可执行的实体。image是由多个layer构成的，每个layer代表dockerfile中的一条指令，每个layer只存储与上一个layer的差异。除了最上层的layer外，其余layer均是只读的，请看图1。
<!-- more -->
<img title="图1" alt="docker镜像和层的关系图" src="http://octvixpq8.bkt.clouddn.com/docker%E9%95%9C%E5%83%8F%E5%92%8C%E5%B1%82%E7%9A%84%E5%85%B3%E7%B3%BB%E5%9B%BE.png"></img>
<br>
<br>
&emsp; container是image在运行时的一个实例，不同的container可以共享同一个image，请看图2。之前已经说过，image是由一个个layer构成的，在创建container的时候，只需要在image的顶层加一个可读可写的layer即可，以后在container中做的修改操作只会在当前这个可读可写层进行。
<img title="图2" alt="docker容器共享镜像图" src="http://octvixpq8.bkt.clouddn.com/docker%E5%AE%B9%E5%99%A8%E5%85%B1%E4%BA%AB%E9%95%9C%E5%83%8F%E5%9B%BE.png"></img>
<br>
<br>
<br>
<br>
### **&sect; 写时拷贝(Copy-On-Write)**
如果某一层中涉及到已经存在的某个文件的修改，docker会首先从上到下遍历每层，找到需要修改的文件后加入缓存以便提高后续操作效率，再将需要修改的文件拷贝到当前的可读可写层，然后再在当前层进行修改。修改完后，原先下层的旧的文件将不再可见。基于此，过多的层级以及过大的层大小均会带来较大的性能损耗以及存储空间的浪费，所以对于重度写的应用，最好将内容写入到docker文件卷中，docker的文件卷是独立于container的，当container删除之后，文件卷依然保留，并且其可以被多个container共用。

### **&sect; 使用**
* docker exec -u $user 可以attach进容器内部并使用指定的用户