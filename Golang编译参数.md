* 编译时设置变量值 go build -ldflags="-X pkg.variable1=value  -X pkg.variable2=value"，可用于编译时自动生成编译信息, 例如:版本信息, 编译branch&&tag, 编译时间等

* go build -tags=linux可实现条件编译，这个tag是在.go文件上方标注的, 例如：
```Go
//+build debug
package main

var TestString string = "test debug"
var TestString2 string = " and it will run every module with debug tag."

func GetConfigString() string {
	return "it is debug....."
}
```

* 逃逸分析 go build -gcflags="-l -m"

* 编译带符号信息的debug版本go build -gcflags="-l -N"，可用dlv进行调试

* Go交叉编译
```Go
// GOOS可选darwin、freebsd、linux、windows
// GOARCH可选386、amd64、arm
编译方法：GOOS=linux GOARCH=amd64 go build main.go
```

* 竞态检测（检查程序中是否存在并发读写但未加锁的变量）
```Go
go build -race
然后运行程序，观察stderr是否有data race提示的文本段出现，并按照给出的堆栈地址修复
```