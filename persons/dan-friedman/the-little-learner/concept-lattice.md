---
title: concept lattice
date: 2026-12-05
---

# 动机

[2026-12-05] 观察 little book 的教学方法。

有时为了解释一个新概念，需要解释这个概念所依赖的概念，
这是「自上而下」的深度优先递归探索，
为了避免认知负担，通常这种探索的层数是两三层。

有时为了引入一个新的基础概念，
需要给出大量的例子，来为读者建立直觉，
这是「自下而上」地为知识的大厦打基础。

好像知识是由一个概念构成的格所组成的，
格中上层的概念依赖于下层的概念。

这里我尝试把我所能体会到的概念格梳理出来。

比如：

```ascii
     D
   /   \
  B     C
   \   /
     A
```

我们自下而上构建概念格，就写：

```scheme
(define-lattice L)

(define-concept A)
(define-concept B)
(define-concept C)

(bottom-up L
  (A B D)
  (A C D))

(top-down L
  (D B A)
  (D C A))
```

# 0: Are You Schemish?

```scheme
(define-lattice learner)

(define-concept scheme-define
  "How to give names to values in Scheme.")

(define-concept scheme-apply
  "Functions are invoked with zero or more arguments

     (<function> <argument> ...)

   mathematical operations are functions.")

(define-concept scheme-lambda)
(define-concept scheme-format-argument)

(bottom-up learner
  (scheme-format-argument scheme-lambda))

(define-concept function-as-value
  "Functions are also values.")

(define-concept function-as-result
  "Functions can result in others functions.")

(bottom-up learner
  (scheme-lambda function-as-value)
  (scheme-define function-as-value))

(bottom-up learner
  (scheme-lambda function-as-result)
  (scheme-apply function-as-result))

(define-concept function-as-argument
  "Functions can be passed as arguments to other functions.")

(bottom-up learner
  (scheme-lambda function-as-argument)
  (scheme-apply function-as-argument))

(define-concept scheme-keyword
  "define and lambda are not functions, but keywords.")

(define-concept scheme-special-form
  "Expressions that begin with keywords
   are known as _special forms_.")

(define-concept scheme-cond
  "cond is short for _conditional_.")

(define-concept scheme-let
  "We use let to define local names inside our functions,
   the names are not visible outside those functions.")

(define-concept recursive-function
  "Where the body of a function refers to
   the name given to the function itself.")

(define-concept same-as-chart
  "To use a solid vertical line on the left
   and shows expressions that are the same as one another.")

(define-concept recursive-wrapper
  "We refer to the portion of the [larger] expression
   excluding the recursive invocation as its _wapper_.")
```

# 1: The Lines Sleep Tonight

```scheme
(define-concept line)
(define-concept data-set)
(define-concept model-parameters)
(define-concept parameterized-function)

(define-concept learning
  "Finding the parameters of a function from a data set
   is known as _learning_.")

(define-concept machine-learning
  "We can define a function that determines model parameters
   for any data set, and such a function is an example of
   what is known as _machine learning_.")
```

# 2: The More We Learn, the Tenser We Become

```scheme
(define-concept tensor)
(define-concept scalar)
(define-concept tensor-length)
(define-concept tensor-shape)
(define-concept tensor-rank)

;; TODO
```

# Interlude I: The More We Extend, the Less Tensor We Get

将标量的函数「逐点扩展」成张量函数。

# 3: Running Down a Slippery Slope

介绍如何把「模型函数」
转化为「极值点」问题中的「目标函数」。

# 4: Slip-slidin’ Away

介绍梯度下降算法。

# Interlude II: Too Many Toys Make Us Hyperactive

用「动态作用域」实现「超参数」。

# 5: Target Practice

具体机器学习例子的练习。

# Interlude III: The Shape of Things to Come

介绍一种 tensor 的缩写。

# 6: An Apple a Day

通过作用于「待参函数」的「修饰器函数」，
实现每次计算梯度时，只用到所有数据集的一个小随机样本。

# 7: The Crazy “ates”

通过抽象出三个接口函数，
使得 `revise` 过程中的每个 parameter 可以带有附加信息。

# 8: The Nearer Your Destination, the Slower You Become

介绍 momentum gradient descent 算法，
对应带惯性/阻尼的粒子在势能面中运动。
也就是模拟「滑滑梯」。

用到了上一章「parameter 可以带有附加信息」这个新特性。

# Interlude IV: Smooth Operator

用「指数加权移动平均」（EMA, exponential moving average），
来实现信号处理中的「一阶低通滤波」，
得到一个对统计学中随机变量的局部一阶矩（局部均值）的估计。

# 9: Be Adamant

介绍 adaptive moment estimation，
用 gradient 的历史决定 learning rate。

用一阶矩给方向，用二阶矩给尺度归一化。

算法的灵感来源从物理学，转向信号处理与统计学。

# Interlude V: Extensio Magnifico!

在之前简单的「逐点扩展」之外，
这一章学习如何实现更灵活的，
依赖于 tensor 的 rank 的函数扩张。

# 10: Doing the Neuron Dance

介绍神经元的生物学类比以及 relu 函数。

用勒贝格积分来论证，
只要参数足够多，
也就是用足够多的 relu 函数做线性组合。
就可以拟合任意函数。

# 11: In Love with the Shape of Relu

这一章讲解如何用 neuron（也就是 `relu`）的线性组合，
来构造一种特殊的 neural network 模型函数，
即「全连接层函数」（fully-connected layer function），
或者称「稠密层函数」（dense layer function）。

定义了 `k-relu` 函数，
可以用来生成任意 dense k-layer 的模型函数。

# 12: Rock Around the Block

> A neural network is fully described
> by a network function and a shape list.

a network function 函数作为扩展函数，
可以作用于任意 tensor。

所以这一章给出把 shape list 这个 meta data
和 network function 组合起来形成 block。

block 之间可以复合，
类似于带有类型的函数复合。

# 13: An Eye for an Iris
# Interlude VI: How the Model Trains
# Interlude VII: Are Your Signals Crossed?
# 14: It's Really Not That Convoluted
# 15: …But It Is Correlated!
