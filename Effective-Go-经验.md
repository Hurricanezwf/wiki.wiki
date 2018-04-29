### 1. 对于小对象而言建议尽量返回对象而不是对象的指针
一方面小对象的拷贝比逃逸到堆中再返回要快，另一方面减少小对象减轻gc
#### 证明:
返回对象指针的情况:
```Go
package main

type Hello struct {
    Name string
}

func New() *Hello {
    return &Hello{                                                                                                                                     
        Name: "zhouwenfeng",
    }   
}

func main() {
    for i := 0; i < 100000; i++ {
        h := New()
        _ = h.Name
    }   
}

// 逃逸分析结果:
// go build -gcflags="-l -m" main.go
// ./main.go:9:9: &Hello literal escapes to heap

// 运行结果:
// time ./main
// ./main  0.00s user 0.00s system 94% cpu 0.006 total
```


返回对象的情况:
```Go
ackage main

type Hello struct {
    Name string
}

func New() Hello {
    return Hello{                                                                                                                                      
        Name: "zhouwenfeng",
    }   
}

func main() {
    for i := 0; i < 100000; i++ {
        h := New()
        _ = h.Name
    }   
}

// 逃逸分析结果:
// go build -gcflags="-l -m" main.go
// 无逃逸结果

// 运行结果:
// time ./main
// ./main  0.00s user 0.00s system 89% cpu 0.002 total
```
