### CPU剖析
  程序中启用runtime的pprof，然后通过浏览器访问http://host:port/debug/pprof/profile ，稍等片刻，剖析程序会进行30s的采样，然后将结果显示到浏览器上。也可采用go tool pprof http://host:port/debug/pprof/profile命令 然后输入top进行汇总查看。


### Heap剖析
程序中启用runtime的pprof，然后通过浏览器访问http://host:port/debug/pprof/heap, 此处会有一些堆的信息、对象数量以及GC统计的信息，详情参照[https://github.com/golang/go/wiki/Performance](https://github.com/golang/go/wiki/Performance)


### GC剖析
设置环境变量GODEBUG=gctrace=1，运行程序，在stderr上会有gc信息显示，此处可了解gc是否占用了大量的CPU


### 变量逃逸分析
go build -gcflags="-m" 可显示出哪些变量由栈逃逸到堆中，在需要减少堆中对象数量时可用到。