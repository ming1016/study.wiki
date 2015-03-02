# Optionals
* swif不允许nil传入，如果要达到能够传nil使用如下方法添加?这个符号标识是
```swift
extension NSAttributedString {
     init(string str: String?)
}
```
* 返回一个可以为nil的返回值
```swift
func parseColorFromHexString(input: String) -> UIColor? {
     // ...
}
```

# 值类型与引用类型
* 值类型赋值和作为参数时都是复制的。值类型包括数字，字符串，数组，字典，枚举，元组和结构体
```swift
var a = "Hello"
var b = a
b.extend(", world")
println("a: \(a); b: \(b)") // a: Hello; b: Hello, world
```
* 引用类型可以有多所有者，一般类都是引用类型
```swift
var a = UIView()
var b = a
b.alpha = 0.5
println("a: \(a.alpha); b: \(b.alpha)") // a: 0.5; b: 0.5
```

# 函数
* 标准函数
```swift
func hello(name: String, age: Int, location: String) {
     println("Hello \(name). I live in \(location) too. When is your \(age + 1)th birthday?")
}
hello("Mr. Roboto", 5, "San Francisco")
```
* 外部参数名称解决调用函数时不确定每个函数参数代表什么的问题
```swift
func hello(fromName name: String) {
     println("\(name) says hello to you!")
}
hello(fromName: "Mr. Roboto")
```

# 语法参考
The Swift Programming Language》中文版：<http://numbbbbb.gitbooks.io/-the-swift-programming-language-/>