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