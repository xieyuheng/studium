---
title: From First-Order Logic to Assertional Logic
author: Zhou Yi
year: 2017
---

# 动机

[2026-11-28]
学习 Assertional Logic 在知识库构建方面的潜在应用。

[2026-11-29]
论文对于实现类似 datalog 的逻辑式语言是有启发的，比如：
- 把等词（assertion）当作头等公民；
- 把 `R(x, y)` 的公式显式化为 `R(x, y) = #t`；
- 把 concept 作为类似引入逻辑式语言。

但是，在 "5 Embedding FOL into Assertional Logic" 一章，
在尝试把一阶逻辑嵌入断言逻辑的过程中，
定义连词和量词时直接用了集合论，
这脱离了形式逻辑系统的主旨，
即「在纯语法层面定义推演规则」。

「纯语法」也可以理解为：
对不同类型表达式的定义要简单，
最简单的 term 所构成的语法树，也可以是图或带有数字；
但是更重要的限制是，处理表达式的算法要简单、正确且高效。

用集合论解释全称量词，并不符合这个准则。

形式逻辑系统确实是要和模型一起研究，
但是形式逻辑系统必须是纯语法的，必须能够独立于模型来定义，
只有这样我们才能用模型论来定义诸如一致性与完备性等元数学定理。
如果不以纯语法为基础，这些元数学定理就无从谈起。

# Abstract

> First-Order Logic (FOL) is widely regarded as one of the
> most important foundations for knowledge
> representation. Nevertheless, in this paper, we argue that
> FOL has several critical issues for this purpose. Instead,
> we propose an alternative called _assertional logic_, in
> which all syntactic objects are categorized as set
> theoretic constructs including _individuals_, _concepts_
> and _operators_, and all kinds of knowledge are formalized
> by _equality assertions_. We first present a primitive
> form of assertional logic that uses minimal assumed
> knowledge and constructs. Then, we show how to extend it
> by definitions, which are special kinds of knowledge,
> i.e., assertions. We argue that assertional logic,
> although simpler, is more expressive and extensible than
> FOL. As a case study, we show how assertional logic can be
> used to unify logic and probability, and more building
> blocks in AI.

# 复习：一阶逻辑

一阶逻辑要配合模型论语义来理解。

一个一阶逻辑系统给定构造不同类型「表达式」的语法规则，
表达式到模型的解释器就是其「模型论语义」：

- 函数符号必须被解释为全函数，但是可能不可计算。
- 谓词符号被解释为一个关系，但是可能不可判定。

# 1 Introduction

> Also, FOL is monotonic in the sense that adding new
> knowledge into a first-order knowledge base always results
> in more consequences. However, human reasoning is
> sometimes nonmonotonic.

propagator model 在配合 lattice 使用时反而要追求单调性。

不单调的数据可以被单调化，
比如在 append-only 数据库（datomic）中，
删除数据不抹除历史，而是追加一个事实，
声明某个先前的断言「在某个时间点之后不再为真」。

> ... although FOL is considered natural for well-trained
> logicians, it is not simple and flexible enough for
> knowledge engineers with less training. One reason is the
> distinction and hierarchy between term level, predicate
> level and formula level. From my own experience as a
> teacher in this subject, although strongly emphasized in
> the classes, many students failed to understand why a
> predicate or a formula cannot be in the scope of a
> function. Another reason is the notion of free occurrences
> of variables.

指出一阶逻辑的两个问题：

- 首先是语言中有多种表达式的类型：
  term predicate function formula。
  这个也可以说有意义的差异是使得被区分的。
  毕竟在为编程语言写解释器的时候也是如此。

- 其次是「自由变元」与「约束变元」所带来的复杂性。
  这个在 lambda 演算中也会遇到。

> ... arbitrary nesting also raises issues. Although natural
> from a mathematical point of view, a nested formula is
> hard to be understood and used.

这个我不认同。
因为嵌套结构的形成，
源于语言中做组合的能力。
只要有组合，就会有表达式的嵌套。
在编程语言中可以用 abstract 和 refactor
来处理「不易理解」的问题。

下面批评说 Modus Ponens 以及数学归纳法等公理，
不能在一阶逻辑以及高阶逻辑的框架内描述。
但是考虑类型论，Modus Ponens 就是函数作用本身，
而数学归纳法可以被 Nat 上的一个内置函数捕捉，
广义的结构归纳法可以由 termination check 算法捕捉。

> We first present the primitive form of assertional logic
> that uses minimal assumed knowledge and primitive
> constructs. Then, we show how to extend it with more
> build- ing blocks by definitions, which are special kinds
> of knowledge, i.e., assertions used to define new
> individuals, concepts and operators. Once these new
> syntactic objects are defined, they can be used as a basis
> to define more.

这就是实现一个解释器的过程。

# 2 Meta Language and Prior Knowledge

这里提到了语言内置的等词作为先验的对象。

问题：这里的等词是否只处理语法意义上的相等？
也就是类型论中的 definitional equality。

# 3 Assertional Logic: the Primitive Form

## 3.1 Capturing the syntax

表达式的类型：

- I -- individuals
- C -- concepts
- O -- operators

> Concepts and operators can be nested and considered as
> individuals as well. If needed, we can have
> - concepts of concepts,
> - concepts of operators,
> - concepts of concepts of operators
> and so on.

我尝试从类型论的角度理解：

- I -- 元素
- C -- 类型
- O -- 函数

在描述一个 operator O 的类型时，
只给出了参数类型 `(C1 ... Cn)`，
而没有给出返回值类型，
只说返回值是 individuals。

下一张 schema term 会给出由函数诱导出的返回类型。

问题：是否允许没有类型的元素？

## 3.2 Representing knowledge

individuals 由 operators 的作用所形成的 term 构成。

> An _assertion_ is of the form
>
>   a = b, (1)
>
> where `a` and `b` are two terms.

> Intuitively, an assertion of the form (1) is a piece of
> knowledge in the application domain, claiming that the
> left and the right side refer to the same object. A
> _knowledge base_ is a set of assertions. Terms and
> assertions can be considered as individuals as well.

assertions 可以作为 individuals，
就给证明论提供了语法基础。

> A _schema term_ is either an atomic concept `C ∈ Concept`
> or of the form `O(C1, ..., Cn)`,

也就是说，对于某个具体的 `O ∈ Operator` 而言，
其返回类型就用具体的 `O(C1, ..., Cn)` 表示。
一个 operator 也定义了一个类型。

注意，这里是精确的 range（值域）而不是 codomain（目标域）。

函数类型可以被拆成参数类型 + 等词。

比如：

```scheme
(claim O (-> C1 ... Cn R))
```

假设用 `type-of` 表示这里重载的 `O(C1, ..., Cn)`，
可以写成：

```scheme
(<= (range O C1 ... Cn) Co)
```

但是，如果说对于 `O` 的参数类型是固定的，
那么返回类型也由 `O` 完全确定，
不需要明显写出 `(C1, ..., Cn)`，
因为这些参数是不能变化的。

集合论的解释是，schema term 是 term 的集合。

> Then, a _schema assertion_ is of the same form as form (1)
> except that terms can be replaced by schema terms.

## 3.3 The semantics

> An _interpretation_ (also called a _possible world_) is a
> pair (∆, I), where ∆ is a domain of elements, and I is a
> mapping function that admits all prior knowledge, and maps
> each individual into a domain element in ∆, each concept
> into a set in ∆ and each n-ary operator into an n-ary
> function in ∆.

prior knowledge 指 domain ∆ 中已有的关系。

# 4 Extensibility via Definitions

这里没有区分定义与 assertion。
实际实现的时候可以考虑区分。

想要在不引入变量的情况下，
通过重载参数类型为参数名来定义是函数（operator）。
这样做是没必要的，直接引入形式参数就可以了。

# 5 Embedding FOL into Assertional Logic

一阶逻辑作为一个形式系统，
是可以独立于集合论语义而存在的。

但是这里的 prior knowledge 包含了集合论，
想要在这里表达一阶逻辑的连词与量词时，必须用到集合论。
这使得这里所定义的系统不能被作为纯粹语法意义上的形式系统来理解。

要知道，现代形式逻辑的核心就在于：
在纯语法层面定义推演规则，
来捕捉人们所感兴趣的语义。
只有这样才能形成证明论。

# 6 Incorporating Probability and More
## 6.1 Integrating assertions with probability
## 6.2 Interactions between logic and probability via assertions
## 6.3 More building blocks
# 7 Discussion, Related Work and Conclusion

> Thirdly, concepts play a central role in assertional
> logic, which is natural for human knowledge
> representation.

assertional logic 的三要素是：

- individuals
- concepts
- operators

palantir 的三要素是：

- object -- 包括 object type 和 instance
- property -- 简单的基础数据类型
- link -- object 之间的关系，包括 link type 和 instance

其实 palantir 是「面向对象编程」的延续，
而不是逻辑式语言的延续。
