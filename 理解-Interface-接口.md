Go的基础哲学继承自C, 大道至简
**接口**作为一个初接触的概念
对于语言功底不深的我来说确实有些过于吃力
下面展开详述

1. 每个类型都有接口, 意味着对那个类型定义了方法集合
```go
// 这段代码定义了具有一个字段和两个方法的结构类型 S
type S struck { i int }
func (p *S) Get() int { return p.i }
func (p *S) Put(v int) { p.i = v }
// 也可以定义接口类型, 仅仅是方法的集合
// 这里定义了一个有两个方法的接口
type I interface {
  Get() int
  Put(int)
}
// 接口的另一个含义, 接口值
func f(p I) {
  fmt.Println(p.Get())
  p.Put(1)
}
```
2. Go实现了 [duck typing](https://zh.wikipedia.org/wiki/鸭子类型) 的设计模式, 因此无须明确一个类型是否实现了一个接口. 当然, Go实现的并非纯粹的DT, 因为如果可能的话Go编译器将对类型是否实现了接口进行静态检查. Go的接口有着许多其他编程语言类似的思路: C++ 中的纯抽象虚基类, Haskell 中的 typeclasses 或者 Python 中的 duck typing. 然而, 没有其他任何一个语言联合了**接口值, 静态类型检查, 运行时动态转换 以及 无须明确定义类型适配一个接口**.
```go
// 定义另外一个同样实现了接口I的类型
type R struct { i int }
func (p *R) Get() int { return p.i }
func (p *R) Put(v int) { p.i = v }
// Go 没有函数重载的概念, 通过给相同函数定义不同的接受者来定义不同方法
// 此时 func f 由于以接口作为参数, 需要对参数类型进行判断
func f(p I) {
  switch t := p.(type) {
    case *S:
    case *R:
    case S:
    case R:
    default:
  }
}
// Tips: 在 switch 之外使用 (type) 是非法的!

// 当然, 类型判断不是唯一的运行时得到类型的方法.
// 可以通过 "comma, ok" 来判断一个接口类型是否实现了某个特定接口
if t, ok := something.(I); ok {
  // 对于某些实现了接口 I 的
  // t 是其所拥有的类型
  // 确定了一个变量实现了某个接口, 可以直接使用
  // t := something.(I)
}
```
3. 空接口, 由于每个类型都能匹配到空接口: interface{}. 我们可以创建一个接受空接口作为参数的普通函数:
```go
func g(something interface{}) int {
  return something.(I).Get()
}
// 值 something 具有类型 interface{}, 意味着方法没有任何约束: 它能包含任何类型
// (I) 是类型断言, 用于转换 something 到 I 类型的接口.
// 如果有这个类型, 则可以调用 Get() 函数
```
4. 方法, 方法是有接受者的函数, 可以在任意类型上定义方法(除了非本地类型, 内建类型)
5. 接口定义为一个方法的集合, 方法包含实际的代码. 一个接口就是定义, 而方法就是实现. 因此, 接受者不能定义为接口类型, 这样做的话会引起 invalid receiver type ... 的编译器错误
6. 接口命名, 根据规则, 单方法接口命名为方法名加上 -er 后缀: Reader, Writer, Formatter等.
7. [Go不能(隐式)转换为slice](https://groups.google.com/forum/#!topic/golang-nuts/Il-tO1xtAyE)
8. 自省和反射
> 这部分比较难, 暂时隐约知道怎么操作, 但是讲不明白, 后面再补