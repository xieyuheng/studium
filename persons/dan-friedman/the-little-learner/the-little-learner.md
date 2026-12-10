---
title: The Little Learner
website: "https://www.thelittlelearner.com"
---

# Foreword by Guy L. Steele Jr.

> This book is _exactly_ right.

> Dan Friedman, with his able and expert co-authors, has
> been writing books in his unique “Little” style for over
> four decades. Every one is a gem, explaining deep and
> important ideas in computer science in bite-sized chunks.
> Dan and his co-authors have raised the “programmed
> learning” question-and-answer format to an art form, to a
> conversational style that seems almost breezy.  This very
> volume introduces two innovations, _nuggets_ and _revision
> charts_, that further streamline the presentation of
> chunks of program code and their behavior.

nuggets 就是代码块。

> The authors themselves remark: “Little” books are all
> about packaging ideas neatly into little boxes.

可否让 AI agent 为某个领域的知识生成 little books？

# Preface

> Deep learning, an emerging area of artificial
> intelligence, has revolutionized the way problems are
> solved, be it winning at Go, recognizing cats in pictures,
> or asking a smart speaker to order pizza. The most
> beautiful thing about deep learning is how simple pieces
> come together to solve large, complex problems. How can we
> understand what makes these deep learning tools work? Our
> approach is to build them, a little bit at a time, and
> watch them work.

> This book builds up a collection of concepts, with nearly
> all of them being functions.

因此「文学式编程」也应该以用函数表达的概念为元素，
而不是以任意的代码片段为元素。

> We also categorize key properties as either _rules_ or
> _laws_. Our rules are about the structure of entities,
> like their sizes. Our laws, on the other hand, are about
> the behavior of entities, like their equalities and
> invariants.

structure knowledge and behavior knowledge of entities。

# 0: Are You Schemish?

复习一下 Scheme。

# 1: The Lines Sleep Tonight

介绍 line 这个简单的函数。

```
y = w x + b
```

```scheme
(define line
  (lambda (x)
    (lambda (w b)
      (+ (* w x) b))))
```

> Here, though, we deal with a different kind of problem,
> where `x` is known, but `w` and `b` must be figured out
> from a bunch of given values of `x` and `y`.

从这个反向的参数顺序，
已经可以看到机器学习的特点了。

形式参数的分类：

- w，b -- parameters
- x -- argument

翻译建议：

- w, b 是「模型参数」，或「可学习参数」
- x 是「自变量」，或「输入数据」

> Functions that accept parameters after the arguments are
> known as
>
>   parameterized functions
>
> Parameterized functions are used where we must figure out
> the right values for the parameters (here, `w` and `b`)
> from given values of `x` and the corresponding values of `y`.

已知「带参数的函数」（parameterized functions）
和输入输出的「数据集」（data set），
就可以推测出合理的模型参数（parameters）。

带参数的函数：

```
y = w x + b
```

数据集：

```scheme
(define line-xs [2.0 1.0 4.0 3.0])
(define line-ys [1.8 1.2 4.2 3.3])
```

找到最合适的模型参数为 `w = 1` 与 `b = 0`：

- 具体的寻找方式，我们先不讨论。

```
y = x
```

这就是「从数据集学习模型参数」的一个具体例子。

习得模型参数之后，
对于新输入我们就可以预测其输出。

比如对于 `x = 3.79` 预测 `y = 3.79`。

> We refer to this as the _predicted_ `y` for a given `x`.

一句话定义 learning：

> Finding the parameters of a function from a data set
> is known as _learning_.

在这本书中，
结构相关的知识称作 rule，
行文相关的知识称作 law。

这里给出第一条 rule：

> **The Rule of Parameters**
>    (Initial Version)
>
> Every parameter is a number.

> The parameters `w` and `b` here are collectively known as
> the parameter set, which we refer to as `θ`.
>
> So, our `θ` has two parameters. They are referred to as
> members of `θ`.

```scheme
(define line
  (lambda (x)
    (lambda (θ)
      (+ (* (ref θ 0) x) (ref θ 1)))))
```

> Can we define a function that determines `θ` for any data
> set?  Yes, we can, and such a function is an example of
> what is known as _machine learning_.

# 2: The More We Learn, the Tenser We Become

介绍 Tensor 的概念。

所有的实数称为标量（scalar）。

以标量为元素的是 tensor-1：

> [5.0 7.18 π]

- 类似向量和一维数组，但是不允许为空。

以 tensor-1 为元素的是 tensor-2：

> [[7 6 2 5] [3 8 6 9] [9 4 8 5]]

一般的，以 tensor-m 为元素的是 tensor-m+1，
但是有一个条件：所有 tensor-m 的长度必须相等。

tensor 的这个属性叫做 rank。

> The _rank_ of a tensor tells us how deeply nested its
> elements are.

> **The Rule of Rank**
>
> A tensor's rank is the number of left square brackets
> before its leftmost scalar.

如果是在 meta-lisp 中，
可能会有如下函数命名：

```meta-lisp
tensor-length
tensor-get
tensor-shape
tensor-rank
```

作为 tensor-m+1 元素的所有 tensor-m 的长度必须相等。
这个限制可以用来定义 tensor 的 shape。

比如 `[[5.2 6.3 8.0] [6.9 7.1 0.5]]`
的 shape 是 `(list 2 3)`，
因为这个 tensor-2 有 2 个 tensor-1 元素，
每个 tensor-1 有 3 个 tensor-0 元素。

又比如 `[[[5] [6] [8]] [[7] [9] [5]]]`
的 shape 是 `(list 2 3 1)`，
因为这个 tensor-3 有 2 个 tensor-2 元素，
每个 tensor-2 有 3 个 tensor-1 元素，
每个 tensor-1 有 1 个 tensor-0 元素。

scalar 的 shape 是空列表 `(list)`。

一个用来在术语上区分 list 和 tensor 的 rule：

> **The Rule of Members and Elements**
>
> Non-empty lists have members
> and non-scalar tensors have elements.

> **The Rule of Uniform Shape**
>
> All elements of a tensor must have the same shape.

> **The Law of Rank and Shape**
>
> The rank of a tensor is equal to the length of its shape.

```scheme
(define rank
  (λ (t)
    (ranked t 0)))

(define ranked
  (λ (t a)
    (cond
     ((scalar? t) a)
     (else (ranked (tref t 0) (add1 a))))))
```

> **The Law of Simple Accumulator Passing**
>
> In a simple accumulator passing function definition
> every recursive function invocation is unwrapped,
> and the definition has
> - at most one argument that _does not change_;
> - an argument that _changes towards a true_ base test;
> - andanother that _accumulates_ a result.

> Every Scheme system is required to support _tail call
> optimization_ which makes each unwrapped recursive
> invocation behave the same as a loop.

# Interlude I: The More We Extend, the Less Tensor We Get

将标量的函数，
逐点扩展（pointwise extension）成张量函数。

进一步，对于二元函数，
只要一个 tensor 的 shape
是另一个 tensor 的 shape 的后缀，
扩张就都成立。

比如：

- `(list 3)`
- `(list 2 3)`

```scheme
(+ [6 9 1] [[4 3 8] [7 4 7]])
;; =>
[(+ [6 9 1] [4 3 8])
 (+ [6 9 1] [7 4 7])]
```

接受 tenser-1 参数的 `sum-1`，
也可以被扩展为接受 tenser-1+n 参数的 `sum`。
`sum` 会消除 shape 的最后一个元素，
比如 `(list 1 2 3)` 会变为 `(list 1 2)`。

> **The Law of Sum**
>
> For a tensor `t` with rank `r > 0`,
> the rank of `(sum t)` is `r − 1`.

> If we use extended functions to form new functions, then
> the new functions also automatically work in an extended
> fashion.

这里的例子是 `line`。

- 注意，argument 是 tensor；
  parameters 是 list。

```scheme
((line [2 7 5 11]) (list 4 6))
```

> This interlude is about how it is possible to extend
> functions that operate on fixed ranks of tensors into
> functions that also accept tensors of different ranks. We
> use the concept of _descending_ into the higher-ranked
> tensors to accomplish this.

这个扩张将会在之后用来实现「自动微分」，
但是实际的高效的自动微分计算，
是不能使用这种动态语言的方式的，
甚至可能也不能使用这里对于不同 shape 的 tensor 的重载。

问题：静态类型语言应该如何处理未来的自动微分问题？

# 3: Running Down a Slippery Slope

介绍最小二乘法与梯度。

> Let us now return to defining a function to automatically
> find the `θ` that best fits (from frame 27:29) the given
> data set in 24:17. We refer to this `θ` as _well fitted_.

learning 问题是根据数据集寻找模型参数，
机器学习的方法，首先要把这个问题转化为一个「求极值点」问题。
所谓「求极值点」，就是求使得目标函数取极值的模型参数。

> 数据集 + 模型 -> 目标函数

类型如下的「模型函数」：

```meta-lisp
(-> input-data-t parameters-t
    output-data-t)
```

需要被转化为等待数据集的函数：

```meta-lisp
(-> input-data-t output-data-t parameters-t
    real-t)
```

而其中 `input-data-t + output-data-t = data-set-t`，
并且 data set 是已知的，所以就得到「目标函数」：

```meta-lisp
(-> parameters-t real-t)
```

当模型参数为 well fitted 时，目标函数取极值。

> Here we introduce
>
>   successive approximations
>
> a way to find a well-fitted `θ`.

> We determine `θ[0]` and `θ[1]` by arbitrarily starting them
> at `0.0`. We then repeatedly revise `θ` to bring it as
> close as we wish to what it must finally be.

我们需要一个任意的起始 `θ`，
然后找到一个度量模型与数据拟合（fit）程度的方式，
度量的结果称为 loss，然后求解一个 loss 的极值点问题。

> In order to do that, we need to know how far away we are
> from the well-fitted `θ`.
>
> We need a _single_ scalar that tells us how close or how
> far away we are. This scalar is known as the _loss_. The
> well-fitted `θ` would be the one where this loss is as
> close to `0.0` as possible.
>
> When the loss is `0.0`, it is _ideal_.

> We determine this scalar, or loss, every time we revise
> `θ`. Since the loss shows us how far away we are from the
> well-fitted `θ`, we use it as a guide for revising `θ`.

```scheme dashed
(define l2-loss
  (lambda (xs ys)
    (lambda (θ)
      (let ((predicted-ys ((line xs) θ)))
        (sum
         (square
          (sub ys predicted-ys)))))))
```

> In mathematics, the square root of the sum of the squares
> of a tensor-1 is known as L2-norm. The L2-norm is also
> known as Euclidean distance.

我们这里没有 square root，
所以用的是 Euclidean distance 的平方。

> When used as a loss function, however, the square root is
> typically left out. Another variant of this loss function
> divides the sum of the squares by the number of elements
> in the tensor to produce a mean squared error (or MSE)
> loss function.

把对 `line` 定义的 `l2-loss` 一般化：

```scheme solid
(define l2-loss
  (lambda (target)
    (lambda (xs ys)
      (lambda (θ)
        (let ((predicted-ys ((target xs) θ)))
          (sum
           (square
            (sub ys predicted-ys))))))))
```

在带有 auto-currying 的语言中，可以直接写：

```meta-lisp
(define (l2-loss target xs ys θ)
  (let ((predicted-ys ((target xs) θ)))
    (sum (square (sub ys predicted-ys)))))
```

`(l2-loss target)` 称作「待参函数」（expectant function）。

> ... because it is _expecting_ a data set as arguments.

`(l2-loss target xs ys)` 称作「目标函数」（objective function）。

> When provided with a `θ`, the objective function produces
> a scalar representing the loss, which is a measure of how
> far away we are from the well-fitted `θ`.

也就是优化问题中的目标函数。
我们要找到目标函数的最优参数，
使得其函数值（这里的 loss）最小。

下面就要用「逐步逼近法」（successive approximations）
来寻找最优参数，这就需要求出「逐步逼近」的方向，
这就需要「梯度」。

> We have to be wary that our revision of `θ[0]` always
> moves us closer to, but does not overshoot, the ideal
> loss.

> We take a small scalar (like `0.01`), and multiply the
> rate of change by it, and revise `θ[0]` by that amount.

> This small scalar is known as the
>
>   learning rate
>
> Since we use this scalar often, we have a special symbol
> for it: `α`

> The learning rate (usually a very small number between
> `0.0` and `0.01`) is also known as the step size. We'll
> see more of how to find an appropriate learning rate in
> later chapters.
>
> The step size is sometimes written as `λ`, but because we
> already have a meaning for `λ`, we prefer to use a
> different Greek letter.

> **The Law of Revision**
>   (Initial Version)
>
> new `θ[0]` = `θ[0]` − (`α` × rate of change of `loss`
> with respect to `θ[0]`)

其中 rate of change of `loss` with respect to `θ[0]`，
就是 `loss` 函数针对第一个参数的偏导数。

这一章用一个小的扰动 0.0099，
来计算偏导数的近似值，
这种方法是「有限差分」（finite difference）。

# 预习：反向模式自动微分

「反向模式自动微分」
（Reverse-Mode Automatic Differentiation）。

```
z = (x + y) * y
```

一条链上嵌套的表达式，可以用嵌套函数的链式法则求偏导数。

为什么一个变量的多次出现，可以通过累加来计算偏导数？

因为微分研究的是「局部线性化」，
而线性系统满足叠加原理。

线性性的直接后果就是叠加：
几个小扰动一起作用，总效应等于各自单独作用之和，
交叉项是二阶小量，可以忽略。

所以当 `y` 在 `f(x, y)` 中出现两次时，
你可以假装「先只让第一个 `y` 变，再只让第二个 `y` 变」：
- 第一个位置贡献一份 `Δz1`
- 第二个位置贡献一份 `Δz2`
总变化：`Δz ≈ Δz1 + Δz2`
除以 `Δy` 取极限，就是梯度相加。

另外一种理解方式是：
把每次出现看作是不同的变量，
然后再嵌套一层恒等函数，
用恒等函数的链式法则。

```
∂z/∂y = ∂z/∂y1 * ∂y1/∂y
      + ∂z/∂y2 * ∂y2/∂y
```

机器学习的框架，就是要把这个反向传播的计算图，
编译到 GPU 的 primitive 操作（GPU kernel）。
其实机器学习所要解决的，就是一个编译与编译器优化问题。

如此看来，我的工作应该是：

- 设计一个基于 lisp 语法的模型描述语言。
- 得到反向传播计算图，并编译到 GPU kernel。
- 从而完成机器学习任务。

# 4: Slip-slidin’ Away

这一章介绍递归下降法。

上一章我们已经把 learning 问题转化为了「求极值点」问题，
并且大致给出了解决「求极值点」问题的思路。

这一章继续完善「求极值点」问题的解法。

对于固定的 `θ[1]` 而言，
横轴是 `θ[0]` 纵轴是 loss，
画图就可以看出这个「求极值点」问题的全貌。

在这个图中某一点的切线的斜率，
就是梯度在这一点的第一个分量。

> The rate of change that we have determined is the
>
>   slope of the tangent
>
> This slope has a different name so we don't confuse it
> with `θ[0]`. It is known as the
>
>   gradient
>
> A gradient is a general way of understanding the rate of
> change of a parameterized function with respect to _all_
> its parameters.

我们将会用自动微分算法实现一个 `gradient` 函数。

```meta-lisp
(define-type parameter-t tensor-t)
(define-type parameters-t (list-t parameter-t))

(claim gradient
  (-> (-> parameters-t scalar-t) parameters-t
      parameters-t))
```

一个没法在类型中表达的不变量是：
在某个 parameters 上的 gradient，
其形状和 parameters 一致。

注意「自动微分」与「符号微分」的区别，
「符号微分」要求给出某个函数的导数的一般表达式，
而「自动微分」只要求能够计算函数在每一点的具体导数。

先实现一个一般的，用来迭代 `f` 多次的辅助函数：

```scheme
(define revise
  (lambda (f revs θ)
    (cond
     ((zero? revs) θ)
     (else
      (revise f (sub1 revs) (f θ))))))
```

> Now let's get back to defining a (revision) function that
> guides us from one `θ` to the next.

在 revision 中：

> We multiply the gradient for a given parameter by the
> learning rate α and subtract it from that parameter.

如何理解这里的「减法」而不是「加法」？
因为导数度量的是增加的速度，
因此梯度指向损失函数上升最快的方向，

- 如果梯度为正：`∂L/∂θ[i] > 0`，
  说明增大 `θ[i]` 会让损失变大，所以应该减小 `θ[i]`。
  减去一个正数，正好让它变小。

- 如果梯度为负：`∂L/∂θ[i] < 0`，
  说明增大 `θ[i]` 会让损失变小，所以应该增大 `θ[i]`。
  减去一个负数，等于加上一个正数，正好让它变大。

所以统一写成「减去梯度」，
就能自动沿着损失下降最快的方向走，
这叫做「梯度下降」。

> **The Law of Revision**
>   (Final Version)
>
> new `θ[i]` = `θ[i]`
>   − (`α` × rate of change of `loss` w.r.t. `θ[0]`)

> This algorithm for finding parameters is known as
>
>   optimization by gradient descent
>
> Who knew sliding down a slippery slope would be this much
> fun!

# Interlude II: Too Many Toys Make Us Hyperactive

介绍 dynamic scope，
可以用来处理递归下降法中的「超参数」（hyperparameters）。

「超参数」的特点是必须就具体情况通过实验来确定。

我们在练习实现的时候可以不用 dynamic scope，
因为这是一个程序语言级别的功能，
而一般的程序语言没有 dynamic scope 这个功能。

在一般的程序语言中，我们可以使用的备选方案是：

- 方案 A：直接多带一个参数 `options`，
  把需要的所有参数都传到函数里。
  缺点是所有函数都会多一个参数。

- 方案 B：用 stack 来模拟 dynamic scope。

> **The Rule of Hyperparameters**
>
> Every hyperparameter either is a scalar or has no value.

```scheme
(declare-hyper smaller)
(declare-hyper larger)

(with-hypers
    ((smaller 1)
     (larger 2000))
  (+ smaller larger))
```

> A `let`-expression creates a new local name for a value,
> but a `with-hypers` provides a new value for a
> pre-existing name that has been declared as a
> hyperparameter.

为了避免大量传递参数，可能还是需要「方案 B」。
只不过我们可以完全用 stack 实现，
让取 hyperparameter 的表达式变得更 explicit。

比如：

- `with-hyper` 和 `hyper-get` 都实为函数。

```scheme
(with-hyper smaller 1
  (lambda ()
    (with-hyper larger 2000
      (lambda ()
        (+ (hyper-get smaller)
           (hyper-get larger))))))
```

看来这样是不合理的，因为语法太啰嗦了，
还是需要专门实现 dynamic scope 的语法。

scheme 标准中，
直接把 dynamic scoped variable 当作零元函数：

```scheme
(define smaller (make-parameter 0))
(define larger (make-parameter 0))

(parameters
    ((smaller 1)
     (larger 2000))
  (+ (smaller) (larger)))
```

早期 scheme 有 `fluid-let`：

```scheme
(fluid-let
    ((smaller 1)
     (larger 2000))
  (+ smaller larger))
```

其实现方式是先用 `set!` 临时改变局部变量，
在结束之后再 `set!` 回之前的值。

这样实现的好处是：

- 不用声明动态作用域变量。
- 不用额外设置 stack。

缺点是不能正确处理 `call/cc`。

scheme 中有一个专门和 `call/cc`
配合使用的函数 `dynamic-wind`，
利用这个函数，可以实现支持 `call/cc` 的
`make-parameter` 和 `parameters`。

# 5: Target Practice

之前用 line 测试了递归下降法，
line 被称为 target，
这章找更多的 target 函数来练习一下。

target 包括：

- 一个非线性函数 -- 二次函数 quad，
- 一个多元函数 -- 平面 plane。

这里再次需要用「溯因推理」的方式，
猜测出这些 target 的模型。

需要介绍线性与非线性函数，
需要介绍二次函数，等等新概念。
方式是给出简要的精准的定义，
然后再次拆解定义中没有定义的概念。
这最终会像一个树状图一样，
把所有概念的定义产开成常识。

```scheme
(nonlinear-function
 "a nonlinear function is not linear in its arguments."
 (linear-function
  "a linear function one that uses only addition
   and scaling to find its result."
  (scaling
   "scaling multiplies its argument
    by a fixed value or by a parameter.")))

(quadratic-data-set
  "it can be predicted by a quadratic function."
  (quadratic-function
   "Here is a general definition of a quadratic function: ..."))
```

```scheme
(define quad
  (lambda (t)
    (lambda (θ)
      (+ (* (ref θ 0) (square t))
         (+ (* (ref θ 1) t)
            (ref θ 2))))))
```

这个概念树的展开过程中，
可以辅助例子和解释。

另外我们可以发现，
某些概念是用大量的例子来引入的，
比如 "The Little Schemer" 的开头，
对原子性概念的定义。

因此我们可以总结：

- 原子型概念，用大量例子与操作来建立直觉。
- 复合型概念，通过精准简洁的定义来展开概念树。

这是自上而下的讲授方法，
也有自下而上的，比如对 learning 的精确定义之前，
先预习了 function 和 parameters 以及 data set 的概念。

与其说是「概念树」，
不如说是由概念的定义所引出的依赖关系所形成的「概念格」，
底层是假设读者已知「基础概念」，
上层是需要学习的「新概念」。

每个章节，其实都是以线性讲述的方式，
在这个「概念格」中探索了一部分。

介绍 plane 的模型：

```scheme
(define plane
  (lambda (t)
    (lambda (θ)
      (+ (dot-product-1-1 (ref θ 0) t)
         (ref θ 1)))))

(define dot-product-1-1
  (lambda (w t)
    (sum-1 (* w t))))
```

此时 `θ[0]` 和 `t` 都是 tensor-1，
从而扩展了 data sets 和 parameters 的例子。

> **The Rule of Data Sets**
>
> In a data set `(xs, ys)` both `xs` and `ys` must have the
> same number of elements.  The elements of `xs`, however,
> can have a different shape from the elements of `ys`.

数据集是 tensor，比如：

- 尽管最外层的 tensor 只是为了表达「数据集」中的「集」。
  由于集合中的数据形状相等，所以满足 tensor 的要求。

```scheme
(define plane-xs
  [[1.0 2.05]
   [1.0 3.0]
   [2.0 2.0]
   [2.0 3.91]
   [3.0 6.13]
   [4.0 8.09]])

(define plane-ys
  [13.99
   15.99
   18.0
   22.4
   30.2
   37.94])
```

> **The Rule of Parameters**
>   (Final Version)
>
> Every parameter is a tensor.

> **The Rule of θ**
>
> `θ` is a list of parameters
> that can have different shapes.

parameters 的具体形状，
要看 parameters 在模型中的具体用法才能确定。
比如在 plane 这个例子中，
可以根据「类型推导」找出 parameters 的形状，
当然这不是真的类型推导，
因为 shape 信息不再类型中。

在没有 dependent type 的情况下，
也许可以直接把带有 shape 的 tensor 类型内置到语言中。

进一步，也许通过给 meta-lisp 加一个 macro system，
就可以让 meta-lisp 成为 machine learning 的 meta language。

# Interlude III: The Shape of Things to Come

tensor-2 是矩阵。

比如下面的矩阵呢 shape 是 `(2 3)`：

```scheme
[[2 4 5]
 [6 7 8]]
```

比如 shape 为 `(3 1)` 的是 column matrix：

```scheme
[[5]
 [7]
 [8]]
```

而 shape 为 `(1 3)` 的是 row matrix：

```scheme
[[5 7 8]]
```

这一节介绍新的 Tensor 的缩写，
并且要标注 shape 来区分 row vector -- 比如 shape 为 `(3)`，
与 row matrix -- 比如 shape 为 `(1 3)`。

# 笔记：函数类型总结

解释写在代码块之后。

```meta-lisp
(define-type parameters-t (list-t tensor-t))

(define-type target-fn-t
  (-> tensor-t parameters-t tensor-t))
```

`target-fn-t`
也可以称为「模型函数」，从输入预测输出。
- 第一个参数是「输入数据」；
- 第二个参数是「模型参数」或「模型权重」；
- 返回值是「输出数据」。

```meta-lisp
(define-type loss-fn-t
  (-> target-fn-t
      tensor-t tensor-t
      parameters-t
      scalar-t))
```

`loss-fn-t`
通过引入度量，把「寻找模型参数」问题，
转化为一个「求极值点」问题。
- 第一个参数是「模型函数」；
- 第二和第三个参数是「输入数据」和「输入数据」，
  这两个参数构成了「数据集」；
- 第四个参数是「模型参数」；
- 返回值是 loss，即对「预测数据」
  与实际「输出数据」之间差距的度量。

```meta-lisp
(define-type expectant-fn-t
  (-> tensor-t tensor-t
      parameters-t
      scalar-t))

(define-type objective-fn-t
  (-> parameters-t
      scalar-t))
```

`expectant-fn-t`
是 `loss-fn-t` 的 currying，
代表一个在等待数据集。

`objective-fn-t`
是 `expectant-fn-t` 的 currying，
代表「求极值点」问题的「目标函数」。

```meta-lisp
(claim gradient (-> objective-fn-t parameters-t parameters-t))
```

`gradient` 通过梯度下降来解决「求极值点」问题。

# 6: An Apple a Day

本章介绍一个机器学习技巧：
不要每次计算梯度的时候都用完整的数据集，
而是从数据集中取一个小的随机样本。

取样的另外一个原因是，
需要留一些真实数据不用于寻找参数，
而是用于检验模型的预测的数据是否符合真实数据。

> Using a small random sample of a few points from the data
> set produces a good enough approximation of loss, which
> can be used to revise `θ`. We refer to this sample as a
> _batch_ and its generation as _sampling a batch from the
> data set_.

> So, to sample a batch, we generate a few random indices,
> and then select the corresponding elements from `xs` and
> `ys`. We refer to these random indices as
>
>   _a batch of indices_

> **The Rule of Batches**
>
> A batch of indices consists of random indices that are
> natural numbers smaller than `(tlen t)`.

```scheme
(define samples
  (lambda (n s)
    (sampled n s (list))))

(define sampled
  (lambda (n i a)
    (cond
      ((zero? i) a)
      (else
       (sampled n (sub1 i)
         (cons (random n) a))))))
```

> So, now that we know how to randomly sample indices, how
> do we use these indices to get a batch from the data set?
>
> We need a new toy for this!

这里要引入一个新的 primitive 函数 `(trefs t b)`，
看来 primitive 函数都叫做 toy。

```scheme
(declare-hyper batch-size)

(define sampling-obj
  (lambda (expectant xs ys)
    (let ((n (tlen xs)))
      (lambda (θ)
        ;; b -- batch-indices
        (let ((b (samples n batch-size)))
          ((expectant (trefs xs b) (trefs ys b)) θ))))))
```

注意这里函数复合式的设计，
实现 `sampling-obj` 之后，
并不用修改 `gradient-descent` 的实现，
只需要在调用时把 `(expectant xs ys)`
改为 `(sampling-obj expectant xs ys)`。

```scheme
(with-hypers
   ((revs 1000)
    (α 0.01)
    (batch-size 4))
 (gradient-descent
  (sampling-obj
   (l2-loss line) line-xs line-ys)
  (list 0.0 0.0)))
```

如果考虑 currying，这其实是一个函数修饰器：

- 在 Sussman 关于如何灵活地编程的新书中，
  也有提到类似的技巧。

```meta-lisp
(define-type expectant-fn-t
  (-> tensor-t tensor-t
      parameters-t
      scalar-t))

(claim sampling-obj
  (-> expectant-fn-t expectant-fn-t))
```

> This kind of gradient descent where the
> objective function uses sampling is known as
>
>   _stochastic gradient descent_
>
> _Stochastic_ is another way of saying we use random
> numbers to determine our results. Using _samples_ as part
> of our objective function is what makes it stochastic.

> **The Law of Batch Sizes**
>
> Each revision in stochastic gradient descent uses only a
> batch of size `batch-size` from the data set and the ranks
> of the tensors in the batch are the same as the ranks of
> the tensors in the data set.

# 7: The Crazy “ates”

这一章讨论一个关于如何组织代码的工程问题：
即如何在 `revise` 的过程中，
给每个 parameter 增加附加信息来辅助 `revise`。

回顾 `gradient-descent`：

```meta-lisp dashed
(define-type objective-fn-t (-> parameters-t scalar-t))

(claim gradient
  (-> objective-fn-t parameters-t parameters-t))

(claim gradient-descent
  (-> objective-fn-t parameters-t parameters-t))

(define gradient-descent
  (lambda (obj θ)
    (let ((f (lambda (Θ)
               (map (lambda (p g)
                      (− p (* α g)))
                 Θ
                 (gradient obj Θ)))))
      (revise f revs θ))))
```

> One of the reasons why `gradient-descent` from frame 99:5
> is unable to get to its well-fitted `θ` with fewer
> revisions is because it has very little information to
> work from.
>
> Before we get to the details of that, what matters here is
> that we must find a way to hold this information and bring
> it up to date as the parameter is revised.
>
> The first thing to remember is that this extra information
> is associated with each parameter in `θ`.

> **The Law of Revisions**
>
> As long as we make sure that `gradient-descent` accepts an
> initial `θ` and results in a well-fitted `θ`, any
> reasonable way of revising it from the first to the last
> revision is okay.

首先引入 accompanied parameter，
用来保存对应于一个 parameter 的额外信息：

> Whenever a parameter is wrapped in a list, we refer to it as
>
>   _an accompanied parameter_

```scheme
(list p1 p2 p3 ...)
```

改为：

```scheme
(list (list p1) (list p2) (list p3) ...)
```

未来可能有：

```scheme
(list (list p1 ...) (list p2 ...) (list p3 ...) ...)
```

这就是为什么在参数命名上要区分小写的 `θ` 代表 parameters，
与大写的 `Θ` 代表 accompanied parameters。

由于小写的 theta 到大写的 theta 像是「吹气球」，
所以两个方向的转化函数分别叫做 "inflate" 和 "deflate"。

注意这里在函数式语言中实现「接口」（interface）的方式，
由于我们的语言中并没有 record 与 subtype，
所以我们并没有真的定义一个 interface：

```js
interface Representation {
  inflate,
  deflate,
  update,
}
```

而是把每个接口函数作为普通参数，
来在参数层面实现「依赖注入」（dependency injection）。

由于函数可以 currying，
所以这种实现方式用起来也是能在代码中体现意图的，
即「这一组函数，属于一个接口」这个意图。
并且，这样分散的参数传递是更灵活的。

- 唯一的缺点就是「依赖参数顺序」，
  当参数的数量很多时，我们需要能不依赖参数顺序来调用函数。
  这个问题可以通过设计新语法来解决，
  新语法可以专门处理「依赖参数顺序」问题。

> We use these three functions
>
>     inflate deflate update
>
> to generalize `gradient-descent`.
>
> Rather than scattering the three “ates” throughout the
> `gradient-descent`, we pass them to a more general
> `gradient-descent`:

```meta-lisp dashed
(define gradient-descent
  (lambda (inflate deflate update)
    (lambda (obj θ)
      (let ((f (lambda (Θ)
                 (update
                   Θ
                   (gradient obj (deflate Θ))))))
        (deflate
          (revise f revs
            (inflate θ)))))))
```

> We're going to simplify them.
> To do that, let's consider something
>
>   crazy

这里所说的 "crazy" 其实是一个 code smell，
也就是发现这些接口函数中都重复调用了 `map`，
应该把 `map` 抽出来，使得接口函数更简单：

- 注意，尽管 `update` 函数简化为了针对某一个 parameter 而计算。
  但是梯度 `gradient` 依然是就整个 parameters 计算的，
  即 objective 函数对每个 parameter 的偏导数。

```meta-lisp solid
(define gradient-descent
  (lambda (inflate deflate update)
    (lambda (obj θ)
      (let ((f (lambda (Θ)
                 (map update
                   Θ
                   (gradient obj
                     (map deflate Θ))))))
        (map deflate
          (revise f revs
            (map inflate θ)))))))
```

> **The Law of the Crazy “ates”**
>
> For any representation, the three “ates” are concerned
> with only one parameter and its accompaniments, and are
> not directly concerned with either `θ` or `Θ`.

用函数类型来描述「接口」就是：

```meta-lisp
(define-type parameter-t tensor-t)
(define-type parameters-t (list-t parameter-t))

(define-type (accompanied-parameter-t A)
  (pair-t parameter-t A))

(define-type (inflate-fn-t A)
  (-> parameter-t (accompanied-parameter-t A)))

(define-type (deflate-fn-t A)
  (-> (accompanied-parameter-t A) parameter-t))
```

这些函数其实是为 `update-fn-t` 服务的，
目的是把：

```meta-lisp
(define-type update-fn-t
  (-> parameter-t parameter-t
      parameter-t))
```

转化为：

- 第二个 `parameter-t` 参数为 gradient。

```meta-lisp
(define-type (update-fn-t A)
  (-> (accompanied-parameter-t A) parameter-t
      (accompanied-parameter-t A)))
```

这里可以看到，
每个 `update` 函数在做更新的时候已经有更多信息了，
扩展了 state passing 中的 state 的结构。

例子：

- `θ` 为 parameters，元素记为 `p`；
- `Θ` 为 accompanied-parameter，元素记为 `P`。

```scheme
(define naked-i (lambda (p) (let ((P p)) P)))
(define naked-d (lambda (P) (let ((p P)) p)))
(define naked-u (lambda (P g) (let ((p P)) (- p (* α g)))))
```

```scheme
(define lonely-i (lambda (p) (list p)))
(define lonely-d (lambda (P) (ref P 0)))
(define lonely-u (lambda (P g) (list (- (ref P 0) (* α g)))))
```

# 8: The Nearer Your Destination, the Slower You Become

上一章和这一章，完美的展示了，
如何先把代码打开，然后在修改代码。

> For each desired change,
> make the change easy (warning: this may be hard),
> then make the easy change.
>
> -- Kent Beck

由于接近极值点时梯度会逐渐减小到零，
所以如果 learning rate 适合开始阶段的梯度下降，
在接近极值点的时候，下降的速度就变慢了。

> The change that we make to a given parameter at each
> revision is known as the _velocity_ of descent.

注意，velocity 作为 change 是「加」到 parameter 上的。
「梯度下降」公式中的减号，应该被移到 velocity 中。

这里的方案是去积累整个梯度下降路径上的 velocity，
每次都乘上一个因子来减少积累的程度。

本章开头用「接力赛」中累积速度的比喻，
来解释这个 velocity 累加的方案。

> we should boost our velocity by adding some fraction `μ`
> of the velocity `v`, of the previous revision, to the
> change we expect to make in the current revision.

```scheme
(declare-hyper μ)
```

> The hyperparameter `μ` is between 0.0 and 1.0 and
> represents the decimal fraction of the previous velocity
> we want to retain for the next velocity.
>
> The recommended scalar for `μ` is usually about 0.9.

由于我们抽出来了接口函数，
所以实现新算法就是实现新接口：

```scheme
(define velocity-i (lambda (p) (list p (zeros p))))
(define velocity-d (lambda (P) (ref P 0)))
(define velocity-u
  (lambda (P g)
    (let ((v (- (* μ (ref P 1))
                (* α g))))
      (list (+ (ref P 0) v) v))))
```

> this form of gradient descent is known as
>
>  _momentum gradient descent_
>
> That's because we multiply the velocity `v` by a constant
> `μ`. The resulting expression is analogous to the formula
> of momentum in physics.

目前，为了测试这些学习算法确实能加快学习速度，
是通过调整 revision 次数 `revs` 来做测试的。

用 meta-lisp 实现机器学习框架时，
我们可以实现一些画图和动画函数，
这样可以更直观地看到不同算法的效果。

# 笔记：关于 momentum

问题 1：「梯度下降」的想法本来就要求我们在梯度减小时缩小步长。
这样的累积惯性的方式是否与「梯度下降」的想法相互矛盾？

momentum 确实不再保证「每一步的 step 都正比于当前梯度」。
它改变的是优化动态，而不是否定梯下降的基本思想。

普通梯度下降的问题：

- 在狭长峡谷中，垂直于峡谷方向会来回震荡；
- 在平坦区域或鞍点附近，梯度很小，前进会非常慢。

 需要区分「梯度小」和「接近极值」，
 梯度小不一定等于接近极值：

- 可能是平坦平台；
- 可能是鞍点附近；
- 可能是某些方向很平、另一些方向很陡的病态问题。

momentum 方法的作用类似低通滤波/惯性：

- 如果梯度方向持续一致，速度会累积，沿该方向加速；
- 如果梯度来回变号，历史项会相互抵消，抑制震荡；
- 在平坦区域，即使当前梯度很小，之前的速度还能让参数继续走一段。

所以它仍然使用梯度方向，只是不再「只看当前这一刻的梯度」。

使用 momentum 方法时，需要选择合适的参数，
否则在靠近极值点时反而会导致震荡的问题。

问题 2：为什么 momentum 方法可以类比物理学中的动量？

它之所以能类比物理中的 momentum，
是因为它和「带阻尼的粒子在势能面中运动」几乎同构。

普通梯度下降是：

```math
p(t+1) = p(t) - η * g(t)
```

梯度直接决定这一步走多远。

而这里：

```math
p(t+1) = p(t) + v(t+1)
```

梯度先影响速度，速度再影响位置。

速度有「惯性」，保留一部分旧速度。

更新速度时：

```math
v(t+1) = μ * v(t) - α * g(t)
```

其中 μ * v(t) 就是「旧速度被保留下来的一部分」。

- 如果 `μ = 0`，旧速度完全丢掉，退化成普通梯度下降。
- 如果 `0 < μ < 1` ，旧速度按比例衰减，但仍然存在。
- 如果 `μ` 接近 1，惯性很强，速度不容易立刻改变。

「速度不应该瞬间改变」这一点，
就接近「动量」的概念了。

负梯度相当于「力」或「加速度」。

项 `- α * g(t)` 相当于作用在粒子上的力。

所以这里真的是在模拟「滑滑梯」：

> 参数点像一个有质量的粒子，
> 在损失函数 `f` 构成的“地形”上滑动；
> 负梯度是重力/势能力，
> `μ` 是阻尼/摩擦，
> `α` 是力的强度或时间步。

连续形式可以写成带阻尼的运动方程：

```math
x'' + c * x' = − ∇f(x)
```

离散化后就会出现类似：

```math
v(t+1) = μ * v(t) - α * ∇f(p(t))
```

的形式。

在物理中，粒子有惯性，所以：

- 如果力持续朝同一方向，速度会累积，粒子加速；
- 如果力来回变号，惯性会平滑方向，减少震荡；
- 在平坦区域，即使当前力很小，
  之前积累的速度还能让粒子继续走一段。

问题 3：为什么说「动量」的概念，
蕴含了「速度不应该瞬间改变」这一点？

因为物理里的「动量」是一个「状态量 + 惯性」的结构：
动量 `p = m * v` 是物体运动状态的一部分，
而力改变的是动量的变化率，不是直接指定速度。

这个「状态量」不只是包含速度，还包括「质量」，
所以用「动量」表示。

「力改变的是动量的变化率」就是「惯性」概念本身。

总结：就这个 momentum 方法的讨论来看，
发现某个已有方案（梯度下降）中的问题，
并且找到解决方案的过程，是高度依赖知识与经验的。
并且发现问题与求解问题同样重要。

这里所依赖的知识与经验，
正好是物理学的知识与经验。

# Interlude IV: Smooth Operator

> Before we look at other update algorithms,
> we must understand
>
>   _smoothing_

```scheme
(define smooth
  (lambda (decay-rate average g)
    (+ (* decay-rate average)
       (* (− 1.0 decay-rate) g))))
```

> where `decay-rate` must always be a scalar between 0.0 and
> 1.0, `average` is a historically-accumulated average, and
> `g` is a gradient. Both `average` and `g` must be tensors
> of the same shape.

> Here are the original seven scalars from frame 4
>
>   50.3 22.7 4.3 2.7 1.8 2.2 0.6
>
> and the historical averages after they have all been
> smoothed
>
>   5.03 6.8 6.55 6.16 6.07 5.64 5.14
>
> Compare the smoothed seven scalars to the original seven
> scalars.
>
> The smoothed are much smoother than the original
> scalars. In other words, the smoothed scalars don't vary
> as much as the original scalars and the variations between
> them are much gentler.
>
> Repeatedly invoking smooth over these scalars “averages”
> out variations by blending historical scalars with newer
> ones.

decay-rate 0.9 的意思是：
取 90% 历史平均值，以及新数的 10%，
作为新的历史平均值。

> We refer to `decay-rate` as the _rate of contribution_.
> The contribution of earlier items decays as more items are
> incorporated.

> So, _smooth_ seems to be a way of incorporating historical
> information that is less relevant as we move forward.

# 9: Be Adamant

> The velocity-based update algorithm from frame 149:21
> improves the velocity of a revision by borrowing some
> velocity from the preceding revision.

上一章的算法利用「惯性」与「滑滑梯」模型。

> But there are other ways to improve the velocity of a
> revision. These algorithms work by modifying the fraction
> of the gradient used at each revision.

这一章要在 learning rate 上做文章，
也就是这里所说的 "fraction"。

问题：这一章的算法是否也与某个物理模型相对应？

> Because α (learning rate) represents the fraction of the
> gradient we're going to use as our velocity, another
> approach to addressing this problem is to make this
> fraction _adaptive_.
>
> Adaptive here means that the fraction is decided based on
> the gradient and its historical values.

gradient 的历史决定 learning rate，
应该如何决定呢？
就是使用 gradient「历史平方平均数」的倒数，
也就是平方（为了取正数）的「历史平均值」的平方根的倒数。

也就是要调用上一个 interlude 的 `smooth` 函数，
因此需要一个新的 hyperparameter 代表 decay rate：

```scheme
(declare-hyper β)
```

```scheme
(define rms-i (lambda (p) (list p (zeros p))))
(define rms-d (lambda (P) (ref P 0)))
(define rms-u
  (lambda (P g)
    (let ((r (smooth β (ref P 1) (square g))))
      (let ((α (÷ α (+ (square-root r) ϵ))))
        (list (- (ref P 0) (* α g)) r)))))
```

其中，`ϵ` 是为了避免 0 做除数的 _stabilizer_。

我们还是需要起始的 `learning-rate` 这个常数，
但是不用再纠结它的取值了，
因为我们将用历史数据来计算 `adaptive-learning-rate`。

> This version of gradient-descent has the somewhat cryptic
> name _RMSProp_.
>
> The term _RMS_ stands for _root mean square_, which
> reflects the fact that we use the _mean_ (i.e., the
> smoothed historical average) of the _squares_ and then
> take its _square root_. The suffix Prop is a contraction
> of the term _back propagation_.

并且可以把这里修改 `learning-rate` 的技巧，
和前一章的 momentum gradient descent 结合起来用，
得到 ADMA 算法。

```scheme
(define adam-i
  (lambda (p)
    (let ((v (zeros p)))
      (let ((r v))
        (list p v r)))))
(define adam-d (lambda (P) (ref P 0)))
(define adam-u
  (lambda (P g)
    (let ((r (smooth β (ref P 2) (square g))))
      (let ((α (÷ α (+ (square-root r) ϵ)))
            (v (smooth μ (ref P 1) g)))
        (list (- (ref P 0) (* α v)) v r)))))
```

> The name of this algorithm, Adam, is short for _adaptive
> moment estimation_.  It is _adaptive_ because it uses an
> adaptive learning rate.
>
> The accompaniment `v` is known as the gradient's 1st
> moment and `r` its 2nd moment.

> **The Law of Gradient Descent**
>
> The `θ` for a target function is learned by using one of
> the gradient descent functions.

# 笔记：继续追问物理类比

回答上一章开头的疑问：
这一章的算法 RMSProp 和 ADAM，
是否也与某个物理模型相对应？

momentum gradient descent：
对应带惯性/阻尼的粒子在势能面中运动。

RMSProp：
没有显式速度状态，
更像过阻尼粒子 + 随时间/方向变化的自适应阻尼。

> 粒子在势能面中运动，受到的负梯度是力；
> 但这个介质的阻力不是常数，
> 而是根据该方向最近受力幅度的历史调整。
> 力持续很大时，阻力增大、步长减小；
> 力很小时，阻力减小、步长相对增大。

RMSProp 相当于一个过阻尼粒子，
其阻力系数正比于最近梯度幅值的 RMS。

Adam：
可以类比为同时带惯性和自适应阻尼/质量的粒子，
但这里的 "moment" 是统计矩，不是物理动量；
这个物理模型是构造出来的类比，不是算法的直接来源。

- momentum = 物理里的「动量/惯性」；
- moment = 统计里的「矩」。

「统计矩」是统计学中与随机变量相关的概念。

比如：

- 一阶原点矩：`E[X]`，就是均值；
- 二阶原点矩：`E[X^2]`，就是均方值；
- 方差是中心二阶矩：`E[(X − EX)^2]`。

「矩」是描述一个分布的特征量：
均值描述中心位置，
均方描述幅度/尺度。

把当前梯度 `g(t)` 看成一个随训练过程变化的随机量，
Adam 维护两个指数移动平均：

```math
v(t) = smooth(μ, v(t-1), g(t))
r(t) = smooth(β, r(t-1), g(t)^2)
```

它们分别近似：

```math
v(t) ≈ E[g(t)]
r(t) ≈ E[g(t)^2]
```

所以：

- `v` 是梯度的一阶矩估计，即梯度的平滑均值，
  表示「最近梯度大致朝哪、有多大」；
- `r` 是梯度平方的二阶矩估计，即梯度的平滑均方，
  表示「最近梯度的典型幅度平方」。

更新时用 `v` 除以 `r` 的平方根，
也就是用一阶矩给方向，用二阶矩给尺度归一化。

- 「归一化」可以让我们避免在梯度整体变大或变小时，
  调整 learning rate 这个超参数。

它之所以有「惯性」效果，
是因为用了指数移动平均，
保留了历史信息；
但「一阶矩」这个名字来自统计，不来自物理。

利用 Hessian 矩阵（精确曲率），
牛顿法这类二阶优化算法，
可以直接计算出理想的更新步长：

```math
ϵ = −H^−1 ∇f(x)
```

理论上能更快地直达局部最小值。

可以理解为 RMSProp 和 Adam 方法，
用了一个非常粗略的近似来代替真正的 Hessian 矩阵。

参考：

- [DeepSeek / 关于机器学习的物理模型](https://chat.deepseek.com/share/vdszu1cyzh8rg4pixp)

# Interlude V: Extensio Magnifico!

在之前简单的「逐点扩展」之外，
这一章学习如何实现更灵活的，
依赖于 tensor 的 rank 的函数扩张。

判断 rank 的辅助函数：

```meta-lisp
(claim of-rank? (-> int-t tensor-t bool-t))
(define of-rank?
  (lambda (n t)
    (cond
      ((zero? n) (scalar? t))
      ((scalar? t) #f)
      (else (of-rank? (sub1 n) (tref t 0))))))
```

> ... when extending a function `f`, we must also accept its
> _base rank_ `n` as an argument.

```meta-lisp
(claim ext1
  (-> (-> tensor-t tensor-t) int-t
      (-> tensor-t tensor-t)))
(define ext1
  (lambda (f n)
    (lambda (t)
      (cond
        ((of-rank? n t) (f t))
        (else (tmap (ext1 f n) t))))))
```

> The function `tmap` takes a function `f` and a tensor `t`
> as arguments, and invokes `f` on every element of `t` and
> assembles the results into a tensor.

```meta-lisp
(claim tmap
  (-> (-> tensor-t tensor-t)
      tensor-t
      tensor-t))
```

使用 `ext1` 来扩展固定 base rank 的函数：

```scheme
(define square-root (ext1 square-root-0 0))
(define zeros (ext1 (lambda (x) 0.0) 0))
(define sum (ext1 sum-1 1))
```

注意，我们没法在类型系统中表达 tensor 的 shape 和 rank，
因此 `square-root` `sum-1` 这些函数，
都会在输入 tensor 的 rank 不匹配时报错。

问题：如果有 dependent type，
可否在类型系统中表达 tensor 的 shape？

也许在 dependent type 中，
`flatten-2` 的类型可以表达为：

```meta-lisp
(claim flatten-2
  (forall* ((m int-t)
            (n int-t))
    (-> (tensor-t (shape m n))
        (tensor-t (shape (* m n))))))
```

而 `tmap` 的类型可以表达为：

```meta-lisp
(claim tmap
  (forall* ((n nat-t) (s1 shape-t) (s2 shape-t))
    (-> (-> (tensor-t s1) (tensor-t s2))
        (tensor-t (cons n s1))
        (tensor-t (cons n s2)))))
```

`ext1` 的类型可以表达为：

```meta-lisp
(claim ext1
  (forall* ((s1 shape-t) (s2 shape-t))
    (-> (-> (tensor-t s1) (tensor-t s2))
        (forall* ((u shape-t))
          (-> (tensor-t (append u s1))
              (tensor-t (append u s2)))))))
```

用 `ext1` 扩展 `flatten-2`：

```scheme
(define flatten (ext1 flatten-2 2))
```

为了实现二元函数的扩展函数 `ext2`，
还需要一些辅助函数：

```meta-lisp
(claim rank>
  (-> tensor-t tensor-t
      bool-t))
(define rank>
  (lambda (t u)
    (cond
      ((scalar? t) #f)
      ((scalar? u) #t)
      (else (rank> (tref t 0) (tref u 0))))))

(claim of-ranks?
  (-> int-t tensor-t
      int-t tensor-t
      bool-t))
(define of-ranks?
  (lambda (n t m u)
    (cond
      ((of-rank? n t) (of-rank? m u))
      (else #f))))
```

> Now, we're ready to define `ext2`.
>
> It is similar in its basic structure to `ext1`, but
> because the base function that is being extended has two
> arguments instead of one, we need _two_ base ranks

```meta-lisp
(claim ext2
  (-> (-> tensor-t tensor-t tensor-t) int-t int-t
      (-> tensor-t tensor-t tensor-t)))
(define ext2
  (lambda (f n m)
    (lambda (t u)
      (cond
        ((of-ranks? n t m u) (f t u))
        (else
         (desc (ext2 f n m) n t m u))))))
```

`desc` 是 "descend into tensor" 的意思：

```meta-lisp
(claim desc
  (-> (-> tensor-t tensor-t tensor-t)
      int-t tensor-t
      int-t tensor-t
      tensor-t))
(defien desc
  (lambda (g n t m u)
    ;; (shape T...) (shape S... U...) ->
    ;; (shape S... T... U...)
    ((of-rank? n t) (desc-u g t u))
    ;; (shape S... T...) (shape U...) ->
    ;; (shape S... T... U...)
    ((of-rank? m u) (desc-t g t u))
    ;; (shape L T...) (shape L U...) ->
    ;; (shape L T... U...)
    ;; - 这一步是一个特殊的对 shape 中具体 tlen
    ;;;  的 pattern match。
    ((eq? (tlen t) (tlen u)) (tmap-2 g t u))
    ;; (shape S... R1...) (shape R2...) ->
    ;; (shape S... R1... R2...)
    ;; - R1... 和 R2... 长度相等。
    ((rank> t u) (desc-t g t u))
    ;; (shape R1...) (shape S... R2...) ->
    ;; (shape S... R1... R2...)
    ;; - R1... 和 R2... 长度相等。
    (else (desc-u g t u))))

(claim desc-t
  (-> (-> tensor-t tensor-t tensor-t)
      tensor-t tensor-t
      tensor-t))
(define desc-t
  (lambda (g t u)
    (tmap (lambda (et) (g et u)) t)))

(claim desc-u
  (-> (-> tensor-t tensor-t tensor-t)
      tensor-t tensor-t
      tensor-t))
(define desc-u
  (lambda (g t u)
    (tmap (lambda (eu) (g t eu)) u)))
```

其中 `tmap-2` 类似于 `tmap`：

```meta-lisp
(claim tmap-2
  (-> (-> tensor-t tensor-t tensor-t)
      tensor-t tensor-t
      tensor-t))
```

这里 `desc` 的定义是很特殊的，
其中所有 clause 都是判断 rank，
只有第三个 clause 判断 `tlen`，
这可能只是为了 `dot-product-1-1` 可以被正确扩展。

改善：也许，应该不要有这种特殊处理，
而是分出来两个行为不同的 `ext2` 函数。

最简单的有 `ext2` 函数是：

- 这是一种 extra shape `u` 相同的 `ext2`，
  只用到了 desc 的第三个 clause，
  即调用 `tmap-2` 的 clause。

```meta-lisp
(claim ext2
  (forall* ((s1 shape-t) (s2 shape-t) (s3 shape-t))
    (-> (-> (tensor-t s1) (tensor-t s2) (tensor-t s3))
        (forall* ((u shape-t))
          (-> (tensor-t (append u s1))
              (tensor-t (append u s2))
              (tensor-t (append u s3)))))))
```

使用这里的 `ext2` 的例子：

```scheme
(define + (ext2 +-0-0 0 0))
(define * (ext2 *-0-0 0 0))
(define dot-product (ext2 dot-product-1-1 1 1))
```

> We can use `ext2` in other ways. For example, we can
> define a function `*-2-1`

```scheme
(define *-2-1 (ext2 * 2 1))
```

注意，`*-2-1` 是一种特殊的逐点扩张，而不是矩阵向量乘法。

> We're using different base ranks. This means that `*-2-1`
> descends into both its arguments until it has reached a
> tensor-2 in its first argument, and a tensor-1 in its
> second argument, and then invokes `*` only on them.

比如下面观察 `*-2-1` 对 shape 的影响：

- 可以发现，情况是非常复杂的，
  是依赖于 `desc` 的具体定义的。
  这种复杂的情况可能应该被避免，
  所以我们也许应该直接用针对特殊 rank 的 tensor 函数。

```meta-lisp
(shape m n) (shape n) -> (shape m n)
(shape a m n) (shape n) -> (shape a m n)
(shape m n) (shape b n) -> (shape b m n)

;; 由于 `desc` 的定义中的第三个 tlan 相关的 clause，
;; 我们会有下面的（也许是不合理的）结果：
(shape a m n) (shape a b n) -> (shape a b m n)
(shape a m n) (shape b n) -> (shape a b m n)

;; 也许应该要求相对于两个 base rank 的 extra rank 相等时，
;; 才使用 tmap-2，从而达到下面的效果：
(shape a m n) (shape a n) -> (shape a m n)

;; 而按照当前的定义，我们将得到：
(shape a m n) (shape a n) -> (shape a a m n)
```

问题：可否用 dependent type 给这一章中出现的，
动态性很强的函数以类型？
比如 `tmap` `tmap-2` `ext1` `ext2`。

# 10: Doing the Neuron Dance

> So far, our target functions have been very limited.
>
> Functions like `line`, `quad`, and `plane` use only a
> small number of parameters, and are suitable for only
> certain kinds of data sets that can be modeled by these
> simple functions.
>
> If we have more complex target functions, we could teach
> them to recognize irises and other things using data sets
> that consist of appropriately labeled images.
>
> Or, we could teach them to recognize objects, faces, and
> other interesting features in images. Or, understand
> speech, or written language, or do many other things that
> are otherwise difficult for machines to do.

下面介绍用来构造复杂「模型函数」的基础函数：

```meta-lisp
(claim rectify-0 (-> scalar-t scalar-t))

(define rectify-0
  (lambda (s)
    (cond
      ((< s 0.0) 0.0)
      (else s))))

(claim rectify (-> tensor-t tensor-t))

(define rectify (ext1 rectify-0 0))
```

> Nonlinear functions like rectify are referred to as
> _deciders_. They make a small decision about their
> arguments and transfer the decision to their result.
>
> Otherwise known as _activation functions_. We use the term
> _deciders_ here to emphasize their intent.

称 activation functions 为 deciders，
activation 来自「神经网络」的比喻，
但是 decider 这样的命名更接地气。

> Using a decider as one of the smaller functions in our
> collection of functions allows us to make tiny decisions
> involving just a few parameters that assimilate into a
> final decision such as what kinds of irises we have.

下面介绍带有「模型参数」的基本函数 `linear-1-1`：

- 与之前的 `plane` 完全一样。
  其实是一个用来形成「线性组合」的函数。

```meta-lisp
(define linear-1-1
  (lambda (t)
    (lambda (θ)
      (+ (dot-product (ref θ 0) t)
         (ref θ 1)))))
```

这里 `-1-1` 后缀的意思是 `t` 与 `(ref θ 0)` 都是 tensor-1。

> We compose the non-parameterized, nonlinear decider
> `rectify` with `linear-1-1` to get this parameterized
> nonlinear function, `relu-1-1`

```meta-lisp
(define relu-1-1
  (lambda (t)
    (lambda (θ)
      (rectify ((linear-1-1 t) θ)))))
```

> The name `relu` is short for _rectifying linear unit_.
>
> It rectifies the scalar result of `linear-1-1`.

翻译为「整流线性单元」，
来自电子学中的「整流」（rectification），
是把交流电变成直流电，让电流基本只往一个方向流。
对信号做「整流」，就是只保留正值、把负值压掉。

下面对 "weight" 这个概念的解释，
是以对 "decider" 的解释为铺垫的。
看似简单的解释，其实是很有本领的。

> The function `relu-1-1` makes a _weighted decision_ about
> its argument tensor `t`.
>
> Each element of the tensor `θ[0]` is known as a
> _weight_. Each weight decides how much the corresponding
> element in the argument matters in the final decision.
>
> The closer a weight is to `0.0`, the less that element in
> the argument matters.
>
> It is known as a _bias_. It is similar to `b` also from
> frame 22:11.
>
> The bias parameter shifts the point at which `rectify`
> makes its decision to result in `0.0`.

之前直线的方程参数名为 `w` 和 `b`，
正是因为有 weight 和 bias 的意思。

> Functions like relu are known as _artificial neurons_.
> Each neuron has a linear part, like `linear-1-1`,
> and a nonlinear decider like `rectify`.

> **The Rule of Artificial Neurons**
>
> An artificial neuron is a parameterized linear function
> composed with a nonlinear decider function.

> Let's see an illustration of how multiple uses of relus
> can be combined to do more interesting things.

生物学类比：

> The function `relu-1-1` is a simplified model of how real
> neurons in the brain work.
>
> This is also why our compositionally constructed target
> functions are known as _neural networks_, or neural nets
> for short.

用一些例子建立 `relu` 函数的直觉。

下面可以用据勒贝格积分来说明，
参数不同的 `relu` 函数的线性组合，
可以用来模拟任意函数：

首先，两个 `w` 参数相同 `b` 参数不同的 `relu` 相减，
可以得到一个 `half-strip`，
即向右无限延伸的条状函数。

```meta-lisp
(define half-strip
  (lambda (x θ)
    (- ((relu-1-1 (@tensor x)) (@list (ref θ 0) (ref θ 1)))
       ((relu-1-1 (@tensor x)) (@list (ref θ 0) (ref θ 2))))))
```

其次，两个高度相同的 `half-strip` 相减，
可以得到一个 `full-strip`，
即一个两边都有边界的条状函数，
像是一个矮的梯形台子。

```meta-lisp
(define full-strip
  (lambda (x θ)
    (- (half-stripe x (@list (ref θ 0) (ref θ 1) (ref θ 2)))
       (half-stripe x (@list (ref θ 3) (ref θ 4) (ref θ 5))))))
```

这些条状函数可以堪称是勒贝格积分中的微元，
只要有足够多的参数，也就是足够多的 `relu` 的线性组合，
就可以用来拟合任意函数。

> Just how interesting a function we can come up with is
> usually estimated by the number of parameters available
> for us to update and the number of invocations of
> `relu-1-1` we rely on.

如此得到的是「局部线性近似」（piecewise-linear approximation）。

> The results are known as the theorems of
> _universal approximation_.

当然，模仿勒贝格积分的方式，
只是拟合函数时使用的笨办法。
实际应用时，是给出足够多的参数，
然后用数据集与机器学习来寻找最佳拟合参数。

# 笔记：生物学类比

最初的生物学类比使用「阶跃函数」（Step Function），
体现了生物神经元「全有或全无」的放电特性。

`relu` 作为 activation function 没有饱和的正值部分，
可以理解为：输入刺激越强，
神经元的「放电频率」（Firing Rate）就越高。

作为神经元的简化模型 `relu` 忽略了时间动态。
真实的神经元活动，
涉及膜电位随时间的积分、不应期、动作电位的精确时序等，
而 ReLU 是一个静态的、无记忆的函数。

相对的，有「脉冲神经网络」（Spiking Neural Network, SNN），
其中信息不仅编码在「发了多少个脉冲」里，
更关键的是编码在「在什么时刻发放脉冲」中。

SNN 的基本单元是「脉冲神经元」。
最常用的是「泄漏积分点火」（Leaky Integrate-and-Fire, LIF）。
它的工作方式高度仿生：

- 积分（Integrate）：接收输入脉冲，膜电位累积。
- 泄漏（Leaky）：膜电位会随时间自然衰减。
- 点火（Fire）：当膜电位超过阈值，
  神经元发放一个脉冲，然后 reset。

如何训练这种神经网络是难点。

# 11: In Love with the Shape of Relu

这一章学习神经网络的 layer。

> We can think of a _layer_ as a group of neurons (like
> `relu-1-1`) that all operate on the same tensor.
>
> More technically, a layer is made up of a _layer function_
> and a `θ` that contains parameters for the layer function.

layer 也是一个 target 函数，
把多个 neuron 组合成一个 layer 时，
neuron 的参数也要组合起来。

比如下面的 target：

- 输入 shape 是 `(list 7)`；
  输出 shape 是 `(list 4)`。

- 两个参数的 shape 分别是：
  - weight `(list 4 7)`；
  - bias `(list 4)`。

```meta-lisp
(lambda (t)
  (lambda (θ)
    (let ((w (ref θ 0)) (b (ref θ 1)))
      (@tensor
        ((relu-1-1 t) (@list (tref w 0) (tref b 0)))
        ((relu-1-1 t) (@list (tref w 1) (tref b 1)))
        ((relu-1-1 t) (@list (tref w 2) (tref b 2)))
        ((relu-1-1 t) (@list (tref w 3) (tref b 3)))))))
```

> Layers with this structure are known as _dense layers_.
>
> Also known as _fully-connected layers_.

「全连接层」（fully-connected layers），
「稠密层」（dense layers）。

假设用 dependent type，那么可以定义 `dense-layer-fn-t`：

- `n` 是输入 tensor-1 的长度。
- `m` 是 neuron 的个数，也是输出 tensor-1 的长度。

```meta-lisp
(claim dense-layer-fn-t (-> nat-t nat-t type-t))

(define (dense-layer-fn-t n m)
  (-> (tensor-t (@list n))
      (tuple-t
        (@list
          (tensor-t (@list m n))
          (tensor-t (@list m))))
      (tensor-t (@list m))))
```

> We say that the _width_ of this layer is `m`.

关于类型 dense layer 的类型：

> **The Law of Dense Layers**
>     (Initial Version)
>
> A dense layer function invokes `m` neurons on an
> `n`-element input tensor-1 and produces an `m`-element
> output tensor-1.

我不理解下面的 "in a single invocation of `*-2-1`" 是什么意思。

> **The Law of Dense Layers**
>     (Final Version)
>
> A dense layer function invokes `m` neurons on an
> `n`-element input tensor-1 that produces an `m`-element
> output tensor-1 in a single invocation of `*-2-1`.

假设 dependent type，看 `*-2-1` 的类型：

```meta-lisp
(claim *-2-1
  (forall* ((m nat-t)
            (n nat-t))
    (-> (tenser-t (@list m n)) (tenser-t (@list n))
        (tenser-t (@list m n)))))
```

`dot-product-2-1` 是矩阵作用于向量：

```meta-lisp
(claim dot-product-2-1
  (forall* ((m nat-t)
            (n nat-t))
    (-> (tenser-t (@list m n)) (tenser-t (@list n))
        (tenser-t (@list m)))))

(define dot-product-2-1
  (lambda (w t)
    (sum (*-2-1 w t))))
```

例子：

```meta-lisp
(the (tenser-t (@list 2))
  (dot-product-2-1
    (the (tenser-t (@list 2 3))
      (@tenser
        (@tenser 2.0 1.0 3.1)
        (@tenser 3.7 4.0 6.1)))
    (the (tenser-t (@list 3))
      (@tenser 1.3 0.4 3.3))))
;; => (@tenser 13.23 26.54)
```

> Here is `linear`, which is similar to `linear-1-1` from
> frame 197:14, except that it uses `•-2-1` instead of `•`.

```meta-lisp
(claim linear
  (forall* ((m nat-t)
            (n nat-t))
    (-> (tensor-t (@list n))
        (tuple-t
          (@list
            (tensor-t (@list m n))
            (tensor-t (@list m))))
        (tensor-t (@list m)))))

(define linear
  (lambda (t)
    (lambda (θ)
      (+ (dot-product-2-1 (ref θ 0) t)
        (ref θ 1)))))
```

> We now define the layer function `relu`, which is similar
> to `relu-1-1` from frame 198:17, except that it uses
> `linear` instead of `linear-1-1`

```meta-lisp
(claim relu
  (forall* ((m nat-t)
            (n nat-t))
    (-> (tensor-t (@list n))
        (tuple-t
          (@list
            (tensor-t (@list m n))
            (tensor-t (@list m))))
        (tensor-t (@list m)))))

(define relu
  (lambda (t)
    (lambda (θ)
      (rectify ((linear t) θ)))))
```

也就是说，由于 `relu-1-1` 的定义中已经带有线性组合函数了。
所以为了形成 layer，也就是形成 `relu-1-1` 的线性组合，
修改其中的线性组合函数 `linear-1-1` 就可以了。

> The list of shapes of the tensor-2 and
> tensor-1 parameters necessary for a layer is
> known as the _shape list_ of the layer.

其实就是说把类型：

```meta-lisp
(tuple-t
  (@list
    (tensor-t (@list m n))
    (tensor-t (@list m))))
```

简化为：

```meta-lisp
(@list
  (@list m n)
  (@list m))
```

也可以定义 `layer-t`：

```meta-lisp
(define (layer-t shape-list)
  (tuple-t (list-map shape-list tensor-t)))
```

使得：

```meta-lisp
(assert-equal
  (layer-t
    (@list
      (@list m n)
      (@list m)))
  (tuple-t
    (@list
      (tensor-t (@list m n))
      (tensor-t (@list m)))))
```

> A _network function_ assembles layer functions together so
> that the output of one layer becomes the input to the next
> layer.

这就是「可组合」的好处：
network function 和 layer function 一样，
也是一种特殊的 target function。

```meta-lisp
(define 1-relu
  (lambda (t)
    (lambda (θ)
      ((relu t) θ))))

(define 2-relu
  (lambda (t)
    (lambda (θ)
      ((relu
         ((relu t) θ))
       (list-drop θ 2)))))

(define 3-relu
  (lambda (t)
    (lambda (θ)
      ((2-relu
         ((relu t) θ))
       (list-drop θ 2)))))
```

这里用了一些篇幅来处理 `k-relu` 的 currying，
看来这个可能是学生所反馈的难点。

注意 `k-relu` 是带有显式 `k` 参数的，
而不是直接用 `θ` 的长度：

```meta-lisp
(define k-relu
  (lambda (k)
    (lambda (t)
      (lambda (θ)
        (cond
          ((zero? k) t)
          (else
           (((k-relu (sub1 k))
             ((relu t) θ))
            (list-drop θ 2))))))))
```

这某种程度上说明了自动 currying 的重要性。

在带有自动 currying 的 meta-lisp 中，
可以直接写最初的最清晰的版本：

```meta-lisp
(define (k-relu k t θ)
  (cond
    ((zero? k) t)
    (else
     (k-relu (sub1 k)
             (relu t θ)
             (list-drop θ 2)))))
```

> It's time for a slightly bigger example. Let's take a
> 3-layer network where the input is a tensor-1 of shape
>
>  (list 32)
>
> and the width of
>
>   the first dense layer is 64
>   the second dense layer is 45
>   the third dense layer is 26
>
> What is the network function for this network?

其类型标注可以写成：

```meta-lisp
(the
  (tuple-t
    (@list
      (tensor-t (@list 64 32))
      (tensor-t (@list 64))
      (tensor-t (@list 45 64))
      (tensor-t (@list 45))
      (tensor-t (@list 26 45))
      (tensor-t (@list 26))))
  (k-relu 3))
```

或：

```meta-lisp
(the
  (layer-t
    (@list
      (@list 64 32)
      (@list 64)
      (@list 45 64)
      (@list 45)
      (@list 26 45)
      (@list 26)))
  (k-relu 3))
```

> Together `(k-relu 3)` and this list of shapes fully
> describe our example neural network.

# 12: Rock Around the Block

前一章定义的 `k-relu`，给定了 `k` 之后，
对所接受的 parameters 完全没有约束，
parameters 的 shape list 必须作为分离的 metadata 给出，
这一章我们改进这一点。

> While this separation is sometimes useful, it is more
> convenient when defining large and complex networks, to
>
>   define the layer functions and shapes together for each
>   layer
>
> and then
>
>   _stack the layers_ to combine them into a single network
>   function and a single list of shapes

这里的 "define layer and shapes together"，
就是类型系统的思想：

> The principle of type theory is:
>
> We should study **terms** and **types** together.
>
> -- Xie Yuheng

> We begin by introducing _blocks_.
>
> A _block_ is short for _network building block_.
>
> A block associates a layer function with its shape list.

在 scheme 中用 list：

```scheme
(define block
  (lambda (fn shape-lst)
    (list fn shape-lst)))
```

如果是在 meta-lisp 中，可以用 `define-struct`：

```meta-lisp
(define-type target-fn-t
  (-> tensor-t parameters-t tensor-t))

(define-type shape-list-t
  (list-t (list-t nat-t)))

(define-struct block-t
  (fn target-fn-t)
  (shape-list shape-list-t))
```

> Now let's see the real magic in these blocks.
>
> As frame 233:71 shows, a neural network is fully described
> by a network function and a shape list.

> Oh, that means a neural network can also be a block!
>
> So stacking blocks together also produces another block.

定义 block 之间的 `block-stacks`，
使得我们可以做如下调用：

```meta-lisp
(block-stacks
  (@list
    (block relu
      (@list
        (@list 64 32)
        (@list 64)))
    (block relu
      (@list
        (@list 45 64)
        (@list 45)))
    (block relu
      (@list
        (@list 26 45)
        (@list 26)))))
```

> **The Law of Blocks**
>
> Blocks can be stacked to form bigger blocks
> and complete networks.

> We can also define functions that produce specific kinds
> of blocks. Here's a useful one

```meta-lisp
(define dense-block
  (lambda (n m)
    (block relu
      (@list
        (@list m n)
        (@list m)))))
```

然后就可以直接写：

```meta-lisp
(block-stacks
  (dense-block 32 64)
  (dense-block 64 45)
  (dense-block 45 26))
```

# 13: An Eye for an Iris

"iris" 同时有「虹膜」和「鸢尾花」的意思，
词源是希腊语中的「彩虹」。

所以这里「识别鸢尾花的眼睛」又是文字游戏。

> 埃德加叔叔的花园里有 150 株鸢尾花，来自 3 个不同物种：
>
>   山鸢尾（Iris setosa）
>   变色鸢尾（Iris versicolor）
>   维吉尼亚鸢尾（Iris virginica）
>
> 每个物种各有 50 株。

这里所用的是真实数据集。
由植物学家 Edgar Anderson 在 1935 年采集，
被统计学家 R.A. Fisher 在 1936 年论文中使用。

> He takes a flower from each plant, and measures
>
>   the width and length of the sepals
>   the width and length of the petals
>
> and he records the species of the plant from which the
> flower has grown.
>
> Uncle Edgar believes that these four scalars are enough to
> correctly classify an iris according to its species.

术语：

- calyx -- 花萼
- sepal -- 萼片
- petal -- 花瓣

TODO

> Degrees of belief is the confidence we have
> about a certain statement.

> In general, the layers closer to the input are
> wider than the layers closer to the output.

> The layers closer to the input are responsible
> for learning some of the more primitive
> characteristics of the data set, and the layers
> closer to the output learn more advanced
> characteristics based on the output produced
> by the earlier layers.

Breaking the symmetry between neurons
-- 使用随即的初始 weights。

He initialization for networks that use rectify:

> ... that formula makes sure that in deep
> networks, the weights stay in a very tight
> cluster around 0.0 so that when a scalar from
> the input tensor is multiplied with weights in
> each layer, the result neither explodes nor
> vanishes.

> **The Rule of Layer Initialization**
>        (Initial Version)
> The bias tensor-1 of a layer is initialized to contain only 0.0
> The weight tensor-2 of a layer is initialized to random scalars
> with a central value of 0.0 and a variance of 2/n where n is the
> length of the input to the layer.

用部分数据来训练，用另一部分数据来测试。

> On larger data sets, the general guideline
> is to use 20% of the data set for testing.
> Since our data set here is quite small, we
> limit the test set to 10%.

> A model is an approximation of an
> _idealized_ function represented by the data
> set. This idealized function yields, for
> every x in the xs of the data set, the
> corresponding y from ys, but also
> produces a y for any given x, even if it is
> not in xs.

这一章的 `randomTensor` 需要用到正态分布。
要写一个能生成符合正态分布的随机数的函数。

引入 model 的概念，
每次 training 都会获得一个 model，
但是只是用函数来实现 model 可能是不合适的，
因为好的 model 的 parameters 应该被保存下来。

# Interlude VI: How the Model Trains

> [for classifiers]
> We say that the model is accurate for
> those inputs where the two classes are
> the same.

> When the classes are not the same,
> we call them _classification errors_.

> The ratio of the number of accurate
> classifications to the total number of
> test inputs we have is known as the
> _accuracy_ of the model.

当决定算法的合适参数（options）时，
可以尝试不同的参数组合，
然后用 accurate 来判断参数是否合适。

> This way of testing different
> combinations for the best one is known as
>
>   _grid search_.

尽管这里把 `grid-search` 定义为了一个语法关键词，
但是也有用函数实现 `grid-search` 的方案，
并且不依赖 dynamic scope。

这里像是 `grid-search` 这种基于实验的方案，
让我感到很不舒服，也许是因为与（可以被机器学习的） parameters 相比，
人们对这些 hyperparameters 的理解并没有那么透彻，
也许科学的探索就是需要这些实验。

# Interlude VII: Are Your Signals Crossed?

利用神经网络，来解码带有噪声的信号。

介绍莫尔斯码，以及用 tensor 表示莫尔斯码的方式。

为了在书中给出 signal 例子时方便，
还设计了一种代表 signal 的 tensor 的缩写，
这也是一种简单的压缩数据的方案。

`tenserZip` -- `[d, n] -> [n, d]` -- 与矩阵转置类似。

> **The Law of Zipped Signals**
> A signal-2 is formed by zipping signal-1s, and the signal-2 as well
> as its constituent signal-1s all have the same number of segments.

由于信息开始的时间可能是任意的，
所以需要使用卷积来消除信号中开始时间的差异。

# 14: It's Really Not That Convoluted

> To decode Alice and Bob's messages,
> we need to now learn about _correlation_
> between two 1-dimensional signals.

> Correlation is a way to detect the
> occurrence of a pattern anywhere within
> a signal.

> We detect a pattern by _scanning_ the
> signal from beginning to end and
> measuring the similarity between a
> portion of the source signal and the
> pattern.

假设有一个已知的信号模式（pattern signal），
将它在需要被识别的对象信号（target signal）上扫过（scan），
然后逐个度量当前信号和信号模式的耦合程度（correlation），
就能在对象信号上找到最符合信号模式的位置。

可以想像，在带有卷积网络中，
开始的时候 pattern signal 是未知的，
需要在学习的过程中找到，因此它们是 parameters。

target signal 在书中被称做 source signal，
pattern single 也叫做 filter 或者 kernel。

注意在 scan 的时候，
要用一半 pattern 从边界开始对比，
这样能够使得结果信号（result signal）
与 target signal 的长度相等，
也能够囊括边界上的 partial match。

> **The Law of Correlation**
>   (Single Filter Version)
> The correlation of a filter of length m with a source signal1 of
> length n, where m is odd (given by 2p + 1), is a signal1 of
> length n obtained by sliding the filter from overlap position −p
> to overlap position n − p − 1, where each segment of the result
> signal1 is obtained by taking the dot product of the filter and the
> overlap in the source at each overlap position.

> What are features?
> Features are specific kinds of patterns
> that we look for in the source.

刚好我最近的工作在处理属性图（attributed graph）
中的特征识别（feature recognition），
很巧在这里遇到 feature 一词。
也许属性图中的特征也可以用卷积神经网络来识别。

> **The Rule of Filters**
> Filters are tensor parameters in a θ.

> In a typical neural network classifier,
> we're simultaneously trying to detect
> multiple features in a single source.

多个 shape 相同的 filter
可以组成一个 filter bank tensor (or just bank)。

> **The Law of Correlation**
>    (Filter Bank Version)
> The correlation of a filter bank of shape (list b m d) with a
> source signal2 of shape (list n d) is a signal2 of shape (list n b)
> resulting from zipping the b signals1 resulting from correlating
> the b filters2 in the bank with the source.

为了保持多个卷积 layer 可以复合，
对结果做了一次 sum。

TODO 以图片识别为例，从直觉上解释高维度 single 的 correlation。

# 15: …But It Is Correlated!

这两章的标题很棒。

> It's Really Not That Convoluted.
> But It Is Correlated!

因为 CNN 的 C 在原始的论文中代表 convolution（mirrored correlation），
但是在现代的实现中，没有必要做 mirror。

> Since filters are learned during training of
> the network, it does not matter if we mirror
> them or not -- they are learned in the
> appropriate direction. So we can avoid the
> mirroring, leaving just the correlation.

TODO

# Epilogue - We've Only Just Begun

## 1 Mathematical foundations

The most relevant mathematical fields:

- Linear Algebra
- Probability and Statistics
- Vector Calculus

Condensed presentation of the necessary mathematics:

- Deep Learning [^1]

Learning from first principles:

- Coding the Matrix [^2]
- Bayesian Statistics the Fun Way [^3]

## 2 Data-generating distributions

> Data sets are a curious entity. They appear like there's nothing
> particularly interesting about them. They just contain a large
> number of points. But in reality, data sets provide us with a
> sampling of the outputs of a _data-generating process_.

> These data-generating processes can be understood in probabilistic
> terms. We associate them with an ideal _probability distribution_,
> which maps each point being generated by the process to the
> probability of its occurrence. We call this the _data generating
> distribution_.

这里对 probability distribution 的定义很棒，

> [it] maps each point being generated by the process
> to the probability of its occurrence.

> The process of learning the θ of a neural network constructs an
> internal approximation of this data generating distribution, and
> applies it to the specific task at hand.

有了所学习到的参数 θ，
就确定了所学习到的函数，
就能重新用来生成数据了。

## 3 Tasks

> Deep learning is all about doing interesting things. The cognoscenti
> have given a somewhat boring name to these interesting things. They
> call them _tasks_.

给机器学习所能处理的问题简单分类：

- Regression（通过函数拟合来做预测）
- Classification（比如鸢尾花的分类问题）
- Translation（比如莫尔斯电码到拉丁字母的的翻译）
  - Style Transfer（比如图片美化，比如自动生成梵高风格的画）
- Generation（比如现在最火的 ChatGPT，生成图片，自动谱曲，等等）

> Neural networks are always designed for a specific task that drives
> the choice of underlying functions and structures. Here we discuss
> some of the ideas that influence the design space.

## 4 Other loss functions

> Cross-entropy loss is usually used in conjunction with a softmax
> decider (we'll see this one soon). In combination, these two
> functions enable training a network with more accuracy and using
> fewer revisions.

> This function [l1-loss] can be used when we don't want outliers in
> the dataset to disproportionately influence the loss.

## 5 More deciders

> The only decider in previous chapters is _rectify_. While it has a
> number of very useful properties and is extremely simple, _rectify_
> is a rather recent development. Earlier neural networks relied on
> nonlinear functions, for example, the _logistic sigmoid_ and the
> hyperbolic _tanh_.

leaky rectify 对于避免某些训练时出现大量 0 的情况。

有方案[^6]可以通过学习获得 leaky rectify 中的反向倾斜角的角度，
而不是作为一个在训练过程中不变的 hyperparameter。

> This function [softmax] always produces a tensor1 that meets the
> criterion of a probability distribution -- each element in it is
> between 0.0 and 1.0, and the elements sum to 1.0. Because of this
> property, a softmax decider is used in conjunction with the
> cross-entropy loss function (which expects a probability
> distribution), making it ideal for the last layer of a classifier
> neural network.

## 6 Higher-dimensional signals

一维的 signal 包括：

- sounds
- seismic vibrations
- variability of temperature

高维的 signal 包括：

- images
- videos

> Higher-dimensional signals give rise to networks that have much
> larger θs since we're now dealing with a much larger amount of
> data. It is not uncommon to see θs containing hundreds of millions
> of scalar parameters in them.

Examples of these networks that make for
extremely interesting architectural explorations:

- AlexNet [^7]
- ResNet [^8]
- VGG [^9]

## 7 Natural language systems

> Text-based tasks such as translation and text classification require
> the processing of natural languages. A neural network designed for
> natural language processing usually relies on very specific layer
> structures that allow the network to learn the relationship between
> words in different parts of a piece of text.

> These networks can learn how ideas are threaded through a sequence
> of sentences and reproduce them as necessary in tasks like
> translation and summarization. Networks such as GPT-3 [^10] carry
> billions of scalars in their θs and are able to handle very complex
> tasks.

> There are two main kinds of architectures used for text processing.
> There is a _recurrent_ neural network architecture that uses an
> output associated with a prior token for processing a future token.
> This allows the network to develop information about the context in
> which a given token appears.

> Recurrent networks are rapidly being replaced by a newer form of
> network based on the idea of _attention_ [^11]. The difference in
> attention-based networks is that they work on whole sequences rather
> than one token at a time. They include a processing block known as a
> _transformer_ that uses attention to provide a mechanism with which
> the network can learn how each token in the input sequence
> influences other tokens.

构造一个简单的使用 attention 和 transformer 的网络，
可以看作是 The Little Learner 的有趣练习，
毕竟现在 ChatGPT 非常火。

## 8 Generative networks

有两种主要的 generative network architectures：

- variational autoencoder [^12]
- generative adversarial network, or GAN [^13]

variational autoencoder 有 encoder 和 decoder 两部分：

- encoder 压缩数据成 code，
- decoder 可以反过来把随机的 code
  还原成类似原数据的数据。

这听起来比 ChatGPT 还有趣，感觉类似于人类的想象力，
比如发现新的图片，乐曲，字体等等。

要知道，人们发现新的数学也在于想象力，
可否用这种 network 来发现新的数学呢？

generative adversarial network 也有两部分：

- generator -- 把随机数变为带有想要属性的数据，
- discriminator -- 用来筛选所生成的数据。

> The clever bit about GANs is that their training is designed in a
> way that both penalizes the discriminator if it is wrong in making a
> judgment and penalizes the generator if it generates the wrong kind
> of output.

generative adversarial network（生成对抗网络），
中的 adversarial（对抗） 就在于此。

这个 clever bit 听起来也是有趣的 idea，具体如何实现呢？

> Training the discriminator and generator together ensures that the
> generator learns how to produce samples that the discriminator will
> accept and the discriminator learns to accept only samples that
> satisfy the application requirements.

## 9 Practical things

> One of the most important elements of the design of a neural network
> is its _capacity_, which can roughly be thought of as the number of
> scalars in its θ.

> If the network has too few, then it won't learn enough about the
> training set, a condition known as _underfitting_.  If it has too
> many, then it will learn to be very specific to the training set,
> a condition known as _overfitting_.

> Even if a network has the appropriate capacity, training it with too
> few revs can lead to underfitting, while training it with too many
> can lead to overfitting.

> Either underfitting or overfitting or both might cause the network
> to not perform optimally. The network will fail to _generalize_ to
> points that lie outside the training set. Selecting networks with
> the right capacity and choosing the hyperparameters carefully is a
> very critical part of the network training process.

这里，可能是因为我们还欠缺足够强大的数学理论来理解 hyperparameters，
因此实验就很重要，最好不要满足于找到合适的 hyperparameters，
而是要勇于做关于 hyperparameters 的假设，
然后用实验数据来验证假设。

这样就和科学研究非常类似了。

实用的技巧：

> First, it always helps to properly track the metrics of a network as
> it trains.  Tracking the training loss, i.e., the value produced by
> the loss function at each of the revs, helps follow how well the
> network is training.

设计结构化的 log 来记录实验过程。

> Second, using a proper validation set to track the relevant
> performance metric associated with the network (such as accuracy of
> predictions) helps determine if the training is proceeding
> correctly.

比如之前用到的 grid-search。

> Third, techniques like _regularization_ are used to manage the
> effectiveness of training. Regularization is the name given to a
> technique of adding an additional term to the loss function that
> influences the direction the gradient descent takes. See Good-fellow
> et al. [^1] for examples of regularization.  This helps train the
> network without under- or over-training it, which improves the
> overall performance of the network for its designated task.

> Fourth, initialization of weights is a significant part of
> training. He et al. [^6] proposed the initialization scheme used in
> this book. This scheme is useful with rectifier-based networks.
> Other schemes such as the one proposed by Glorot et al. [^14] help
> with other types of networks.

## 10 Onwards, little learners!

> This epilogue is a whirlwind tour of the topics and
> sources for curious readers to pursue. With the
> understanding of neural networks gained from this book, we
> hope these topics are less formidable than they would
> otherwise have been.

> À bientôt

# Appendix A: Ghost in the Machine

介绍了利用 Dual Number 进行自动微分的方法，
不用对函数复合而成的表达式做符号处理，
只需要扩展 Number 的定义，
并且再扩展 primitive function，
不需要改变 compound function 的定义，
就能完成自动微分。

据说这个方法是 Clifford 发明的，
Sussman 在讲经典力学的 Scheme 书中也用了这种方法。

在无类型语言中，
可以自由地扩展 primitive function
（需要小心避免递归定义）。
在带有类型检查的语言中，
可能需要重新定义一套 primitive function
（正如我们在 JS/TS 实现中做的那样）。

我们在什么地方可以用类似的技巧呢？

注意不用修改已有的定义就能做扩展，
也是 propagator 的主题。

# Appendix B: I Could Have Raced All Day

TODO

# References

[^1]: I. Goodfellow, Y. Bengio, and A. Courville, Deep Learning. MIT Press, 2016.

[^2]: P. N. Klein, Coding the Matrix: Linear Algebra Through Applications to Computer Science. Newtonian Press, 2013.

[^3]: W. Kurt, Bayesian Statistics the Fun Way. No Starch Press, Inc., 2019.

[^4]: L. Hui and M. Belkin, “Evaluation of neural architectures trained with square loss vs cross-entropy in classification tasks,” in 9th International Conference on Learning Representations, ICLR 2021, OpenReview.net, 2021.

[^5]: A. L. Maas, “Rectifier nonlinearities improve neural network acoustic models,” 2013.

[^6]: K. He, X. Zhang, S. Ren, and J. Sun, “Delving deep into rectifiers: Surpassing human-level performance on imagenet classification,” in Proceedings of the IEEE International Conference on Computer Vision (ICCV), December 2015.

[^7]: A. Krizhevsky, I. Sutskever, and G. E. Hinton, “Imagenet classification with deep convolutional neural networks,” in Advances in neural information processing systems, 2012.

[^8]: K. He, X. Zhang, S. Ren, and J. Sun, “Deep residual learning for image recognition,” in IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 2016.

[^9]: K. Simonyan and A. Zisserman, “Very deep convolutional networks for large-scale image recognition,” in International Conference on Learning Representations, 2015.

[^10]: T. Brown, B. Mann, N. Ryder, et al., “Language models are few-shot learners,” in Advances in Neural Information Processing Systems (H. Larochelle et al., eds.), vol. 33, Curran Associates, Inc., 2020.

[^11]: A. Vaswani, N. Shazeer, N. Parmar, et al., “Attention is all you need,” in Advances in Neural Information Processing Systems (I. Guyon et al., eds.), vol. 30, Curran Associates, Inc., 2017.

[^12]: D. P. Kingma and M. Welling, “Auto-Encoding Variational Bayes,” in 2nd International Conference on Learning Representations, ICLR 2014, Banff, AB, Canada, April 14-16, 2014, Conference Track Proceedings, 2014.

[^13]: I. Goodfellow, J. Pouget-Abadie, et al., “Generative adversarial nets,” in Advances in Neural Information Processing Systems (Z. Ghahramani, M. Welling, et al., eds.), vol. 27, Curran Associates, Inc., 2014.

[^14]: X. Glorot and Y. Bengio, “Understanding the difficulty of training deep feedforward neural networks,” in Proceedings of the Thirteenth International Conference on Artificial Intelligence and Statistics, PMLR, 2010.
