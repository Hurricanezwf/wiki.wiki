### 方法
`go build -ldflags="-X pkg.variable1=value  -X pkg.variable2=value"` \

pkg表示包名

variable1表示包中的变量


### 玩法
* 在编译时自动生成编译信息, 例如:版本信息, 编译branch&&tag, 编译时间等
* 我的gopass项目可以在编译期让用户自己指定一个初始密码, 需要让其输入密码才可使用.