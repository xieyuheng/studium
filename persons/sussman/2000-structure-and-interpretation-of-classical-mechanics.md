---
title: Structure and Interpretation of Classical Mechanics
authors: [Gerald Jay Sussman, Jack Wisdom]
date: 2000
---

# My Motive

SICM 的目的在于，
利用函数式编程中的严格的符号系统，
来介绍经典力学和微分几何。

我学习 SICM 的动机是学会经典力学，
同时也学习用 Scheme 表达知识的方式。

构拟经典力学的历史：

- 初步地观察，使人们区分出空间与空间中的物体。
- 人们观察到物体在运动，
  运动的规律被总结为物体之间有相互作用，并称之为力。
- 人们观察到的相同的力对不同物体的作用效果不同，
  人们引入质量这个物体万有的参数来度量这种不同的作用效果。

[2025-02-13] 上面的动机大概是十年前的了。
现在的动机是 simulation，即完成下面的循环：

```meta-lisp
(define (game)
  (loop (input)
        (simulation)
        (render)))
```

[2026-11-25] 在从 "The Little Learner" 学习机器学习的原理时，
发现用来实现梯度下降的算法，真的是在模拟物理上的「滑滑梯」。

看来在机器学习领域，很多算法的灵感来自物理知识与经验。

[2026-11-29] 看了朗道十卷中力学一卷，
其中对变分法的推导确实充满了模糊与歧义。

# Preface

> Classical mechanics is deceptively simple. It is
> surprisingly easy to get the right answer with fallacious
> reasoning or without real understanding. Traditional
> mathematical notation contributes to this problem.  ... In
> order that the reasoning be clear and unambiguous, we have
> adopted a more precise mathematical notation. Our notation
> is functional and follows that of modern mathematical
> presentations.

> We require that our mathemathematical notations be
> explicit and precise enough so that they can be
> interpreted automatically, as by a computer.

> Computational algorithms are used to communicate precisely
> some of the methods used in the analysis of dynamical
> phenomena. Expressing the methods of variational mechanics
> in a computer language forces them to be unambiguous and
> computationally effective. Computation requires us to be
> precise about the representation of mechanical and
> geometric notions as computational objects and permits us
> to represent explicitly the algorithms for manipulating
> these objects. Also, once formalized as a procedure, a
> mathematical idea becomes a tool that can be used directly
> to compute results.

# 1 Lagrangian Mechanics

> The subject of this book is motion, and the mathematical
> tools used to describe it.
>
> Centuries of careful observations of the motions of the
> planets revealed regularities in those motions, allowing
> accurate predictions of phenomena such as eclipses and
> conjunctions. The effort to formulate these regularities
> and ultimately to understand them led to the development
> of mathematics and to the discovery that mathematics could
> be effectively used to describe aspects of the physical
> world. That mathematics can be used to describe natural
> phenomena is a remarkable fact.

人类寻找模型来解释世界的过程，
也是一个归纳推理的过程，
和机器学习类似：

> Finding the parameters of a function from a data set
> is known as _learning_.
>
> -- The Little Learner

模型所在的空间是整个数学世界，
猜测出来的一个数学构造本身，
也会给出一个参数化的模型，
比如「平方反比定律」中的「平方」就是一个参数。

> There are many conceivable ways a system could move that
> never occur. We can imagine that the juggling pin might
> pause in midair or go fourteen times around the head of
> the juggler before being caught, but these motions do not
> happen. How can we distinguish motions of a system that
> can actually occur from other conceivable motions? Perhaps
> we can invent some mathematical function that allows us to
> distinguish realizable motions from among all conceivable
> motions.

这是「变分法」具体技巧背后更一般的思想。
通过观察所有可能的行为，
与受「未知约束」而产生的实际行为之间的差异。
来研究「未知约束」本身。

比如：

- 语言学中，合法的句子与可能的句子之间的差异。
- 八皇后问题中，所有摆放皇后的方式与符合约束的摆放方式。
  在这个问题中约束是已知的。

> The motion of a system can be described by giving the
> position of every piece of the system at each moment.
> Such a description of the motion of the system is called a
> _configuration path_; the configuration path specifies the
> configuration as a function of time.

「位形路径」（configuration path），
或译为「构形路径」。

```meta-lisp
(define-struct motion-system-t
  (configuration-t type-t)
  (configuration-path-t (-> time-t configuration-t)))
```

例如 juggling pin：

> The juggling pin rotates as it flies through the air; the
> configuration of the juggling pin is specified by giving
> the position and orientation of the pin. The motion of the
> juggling pin is specified by giving the position and
> orientation of the pin as a function of time.

对于 juggling pin 而言：

```
configuration = position + orientation
```

注意，位形坐标不含速度，只包含位置和形态：

- 对质点系，位形是各质点位置；
- 对刚体，包括质心位置和姿态；
- 对连续体，例如弹性杆、弦、膜、可变形固体，
  物体内部各点可以相对运动，位形是形变。
  例如对于沿横轴摆放的弦，
  其位形可以表示为 `y = u(x, t)`，
  也可以用 currying 来理解 `y = u(t)(x)`，
  形变本身由一个 `x` 到 `y` 的函数来描述。
- 对场，则是场位形（场在空间每一点的取值）。

> The function that we seek takes a configuration path as an
> input and produces some output. We want this function to
> have some characteristic behavior when the input is a
> realizable path. For example, the output could be a
> number, and we could try to arrange that the number is
> zero only on realizable paths. Newton's equations of
> motion are of this form; at each moment Newton's
> differential equations must be satisfied.

> However, there is a alternate strategy that provides more
> insight and power: we could look for a path-distinguishing
> functionthat has a minimum on the realizable paths -- on
> nearby unrealizable paths the value of the function is
> higher than it is on the realizable path. This is the
> _variational strategy_: for each physical system we invent
> a path-distinguishing function that distinguishes
> realizable motions of the system by having a _stationary
> point_ foreach realizable path. For a great variety of
> systems realizable motions of the system can be formulated
> in terms of a variational principle.

## 1.1 The Principle of Stationary Action

> Let us suppose that for each physical system there is a
> path-distinguishing function that is stationary on
> realizable paths. We will try to deduce some of its
> properties.

通过我们对运动的直觉，推导出 path-distinguishing function。
能熟练地重复这里的推导过程，就算是学会这一节了。

### Experience of motion

根据我们关于物理运动的日常经验：

- 位形路径应该是连续且光滑的函数。

- 物理系统未来的运动不需要知道系统的整个历史；
  历史对未来的影响已经被压缩到当前状态中。

- 物理系统的运动是确定性的，
  即只要知道了系统的当前状态（通常只是几个参数），
  系统的未来演化方式就是完全确定的。

注意，「能预测未来」不蕴含「能反推历史」，
因为决定未来的映射不一定可逆。

只要位形路径用是依赖于时间的连续且光滑的函数，
就满足这里的直觉。

### Realizable paths

对于可实现的位形路径，
我们也有一些直觉上的要求：

- 线性性：
  如果一个路径是可实现的，
  那么这个路径的任意一个片段（segment）都是可实现的；
  反之如果一个路径被分成了很多片段，
  并且每个片段都是可实现的，
  那么这整个路径就是可实现的。

- 同一性：
  一个路径片段可实现与否，依赖于其上的每一个点。
  并且依赖于每一个点的方式都是一样的，
  每个点都是平等的，没有特殊的点。

- 局部性：
  一个路径片段可实现与否，只依赖于这个片段内的点。
  即路径片段的可实现性是一个局部属性。

因此所要找的「路径区分函数」，
是每一个瞬间的路径片段上的，
某种局部属性的聚合。

「线性性」与「同一性」让我们猜测应该使用积分，
也就是说聚合方式是加法，
此时「路径区分函数」是就某个路径的局部属性而言，
在路径片段上的积分。

这里的注释是：

> We suspect that this argument can be promoted to a precise
> constraint on the possible ways of making this
> path-distinguishing function.

也许确实如此，可以模仿 William Lawvere 在证明 Brouwer 定理时，
原地构造了一个 category 的方式，来处理这里的推理。

> So we will try to arrange that the path-distinguishing
> function, constructed as an integral of a local property
> along the path, assumes an extreme value for any
> realizable path. Such a path-distinguishing function is
> traditionally called an _action_ for the system.

```
action := path-distinguishing function
```

> In order to pursue the agenda of variational mechanics, we
> must invent action functions that are stationary on the
> realizable trajectories of the systems we are studying. We
> will consider actions that are integrals of some local
> property of the configuration path at each moment.

> Let `γ` be the configuration-path function;

```meta-lisp
(define configuration-path-t (-> time-t configuration-t))
(claim γ configuration-path-t)
```

> `γ(t)` is the configuration at time `t`.

```meta-lisp
(claim t time-t)
(claim (γ t) configuration-t)
```

> The action of the segment of the path `γ`
> in the time interval from `t1` to `t2` is:

```
S[γ](t1, t2) = ∫(t1, t2) F[γ]
```

对于「定积分」（definite integral）而言我们不写：

```
∫(t1, t2) f(x)dx
```

因为这是有语法设计缺陷的。

我们是直接写对函数的积分：

```
∫(t1, t2) f
```

```meta-lisp
(claim definite-integral
  (-> (-> time-t real-t) time-t time-t
      real-t))

(claim F
  (-> configuration-path-t time-t
      real-t))

(define (S γ t1 t2)
  (definite-integral (F γ) t1 t2))
```

> where `F[γ]` is a function of time that measures some
> local property of the path. It may depend upon the value
> of the function `γ` at that time and the value of any
> derivatives of `γ` at that time.

这个对 `F` 作为「局部性质的度量」的限制，
并不能在 `F` 的类型中表示出来。
只看类型，感觉 `F` 可以依赖于 path 的整体。

但是，下一步会将 `F[γ]` 分解为 `L ◦ T[γ]`，
此时「局部性质的度量」这一限制就可以被代码表达出来了。
可见类型对限制的表达不完全是，可以寻找别的手段，
其中最常用的就是继续分解函数。

> Traditionally, square brackets are put around functional
> arguments.  In this case, the square brackets remind us
> that the value of `S` may depend on the function `γ` in
> complicated ways, such as through its derivatives.

> The function `F` measures some local property of the
> configuration path `γ`. We can decompose `F[γ]` into two
> parts: a part that measures some property of a local
> description and a part that extracts a local description
> of the path from the path function. The function that
> measures the local property of the system depends on the
> particular physical system; the method of construction of
> a local description of a path from a path is the same for
> any system.  We can write `F[γ]` as a composition of these
> two functions:

```
F[γ] = L ◦ T[γ]    (1.2)
```

注意，这里的 `L ◦ T[γ]` 是 `L ◦ (T[γ])`，
先做函数作用，再做函数复合。

> The function `T` takes the path and produces a function of
> time. Its value is an ordered tuple containing the time,
> the configuration at that time, the rate of change of the
> configuration at that time, and the values of higher
> derivatives of the path evaluated at that time. For the
> path `γ` and time `t`:

```
T[γ](t) = (t, γ(t), Dγ(t), ...)    (1.3)
```

> We refer to this tuple, which includes as many derivatives
> as are needed, as the _local tuple_.

这些信息，都可以看作是 path `γ` 在某一时间 `t` 的局部属性。
因为导数以及高阶导数都是在某一点取极限而算出来的属性。

根据 `F` 的类型，分析 `L` 和 `T` 的类型：

```scheme
(claim F (-> configuration-path-t time-t real-t))

(claim T (-> configuration-path-t time-t local-tuple-t))
(claim L (-> local-tuple-t real-t))
```

> The function `L` depends on the specific details of the
> physical system being investigated, but does not depend on
> any particular configuration path. The function `L`
> computes a real-valued local property of the path.

这一点通过对 `T` 和 `L` 的类型分析可以很明显地看出来。

> We will find that `L` needs only a finite number of
> components of the local tuple to compute this property:
> The path can be locally reconstructed from the full local
> description; that `L` depends on a finite number of
> components of the local tuple guarantees that it measures
> a local property.

光滑函数是无穷次可微函数，
因此可以用局部泰勒展开级数恢复全局函数。

但是这里只用到有限多阶导数，
所以所依赖的仍然是局部性质。

> The function `L` is called a _Lagrangian_ for the system,
> and the resulting action,

```
S[γ](t1, t2) = ∫(t1, t2) L ◦ T[γ]    (1.4)
```

> is called the _Lagrangian action_. Lagrangians can be
> found for a great variety of systems. We will see that for
> many systems the Lagrangian can be taken to be the
> difference between kinetic and potential energy. Such
> Lagrangians depend only on the time, the configuration,
> and the rate of change of the configuration. We will focus
> on this class of systems, but will also consider more
> general systems from time to time.

这这段推导中，我们分离出来了所要求的变量，
也就是 Lagrangian `L`。

下面需要做的，就是通过 `S` 取极值这个条件，
继续推导出 `L` 所满足的微分方程。

然后只需要确定边界条件，
就可以解出一条具体的 realizable path。

> The _Principle of Stationary Action_ asserts that for each
> dynamical system we can cook up a Lagrangian such that a
> realizable path connecting the configurations at two times
> `t1` and `t2` is distinguished from all conceivable paths
> by the fact that the action `S[γ](t1, t2)` is stationary
> with respect to variations of the path.

> For Lagrangians that depend only on the configuration and
> rate of change of configuration the variations are
> restricted to those that preserve the configurations at
> `t1` and `t2`.

这是说在这种情况下，
边界条件只需要 configurations，
不需要 rate of change of configurations。

> For a historical perspective of Maupertuis's, Euler's, and
> Lagrange's roles in the formulation of the principle of
> least action, see Jourdain [25].
>
> [25] P. E. B. Jourdain, _The Principle of Least Action_,
> The Open Court Publishing Company, Chicago, 1913.

Fermat 在光学中提出的「最小作用原理」：

> **Exercise 1.1: Fermat optics**
>
> Fermat observed that the laws of reflection and refraction
> could be accounted for by the following facts:
>
> - Light travels in a straight line in any particular
>   medium with a velocity that depends upon the medium.
>
> - The path taken by a ray from a source to a destination
>   through any sequence of media is a path of least total
>   time, compared to neighboring paths.
>
> Show that these facts do imply the laws of reflection and
> refraction.

我记得 Feynman 的物理学讲义中，
专门有针对这个问题的详细分析。

## 1.2 Configuration Spaces

> Specifying the position of all the constituent particles
> of a system specifies the _configuration_ of the system.

注意，这里关心的是 position，
而不包含时间。

> The existence of constraints between parts of the system,
> such as those that determine the shape of an extended
> body, means that the constituent particles cannot assume
> all possible positions. The set of all configurations of
> the system that can be assumed is called the
> _configuration space_ of the system.

位形（configuration），
位形空间（configuration space）。

> The _dimension_ of the configuration space is the smallest
> number of parameters that have to be given to completely
> specify a configuration. The dimension of the
> configuration space is also called the number of _degrees
> of freedom_ of the system.

位形空间的维度，即自由度。

例如：

- 两个间距固定的质点所组成的系统，
  类似于一个没有粗细的棍子，
  其位形空间的维数为 5。

- 抛接棒（juggling pin）的位形空间的维数为 6，
  三个确定位置，三个确定方向。

> ... the motion of the system may be described as evolving
> along a path in configuration space. The configuration
> path may be specified by a function, the
> configuration-path function, which gives the configuration
> of the system at any time.

位形路径（configuration path）。

## 1.3 Generalized Coordinates

> In order to be able to talk about specific configurations
> we need to have a set of parameters that label the
> configurations. The parameters that are used to specify
> the configuration of the system are called the
> _generalized coordinates_.

上面这句话也可以拆解成如下：

- In order to be able to talk about something
  we need to have name them.
- In order to be able to talk about specific configurations
  we need to label the configurations.
- we use a set of numerical parameters
  to label the configurations.

> We may choose to work with more parameters than necessary,
> but then the parameters will be subject to constraints
> that restrict the system to possible configurations, that
> is, to elements of the configuration space.

> So for the time being we will consider only formulations
> where the number of configuration coordinates is equal to
> the number of degrees of freedom; later we will learn how
> to handle systems with redundant coordinates and explicit
> constraints.

选取座标系的过程，
就是给「位形空间」设计微分集合「图册」的过程，
其中每个「地图」都是「位形空间」中的开集，
到欧氏空间中的开集之间的光滑同胚：

> In general, the configurations form a space `M` of some
> dimension n. The n-dimensional configuration space can be
> parametrized by choosing a coordinate function `X` that
> maps elements of the configuration space to n-tuples of
> real numbers.

这里要区分 `configuration-space-t` 与 `coordinate-space-t`：

- 对于 `coordinate-space-t`，
  我们仍然沿用 `local-tuple-t` 这个类型名。

```meta-lisp
(claim X (-> configuration-space-t coordinate-space-t))
```

`M` 虽然是 dimension n，
但是对 `M` 的描述可能是嵌入在一个高维欧氏空间中的，
比如 `M` 是球面，虽然位形空间的维度是 2，
但是球面本身，是要在三维欧氏空间中用代数方程的零点来描述的。

所以这里的 `X` 是一个很具体的函数，
而不是一个想象中的朴素集合论函数。

只有建立两次座标系，这一节的推导才有意义。
第一次以欧氏空间为基础座标系，
通过「方程的零点」来描述整个位形空间，
此时基础欧氏空间的维数可能大于位形空间的维数。
再用微分流形的方法，建立「局部图册」座标系，
此时可以保证每个局部图册的维数都与位形空间相同。

> For a given configuration `m` in the configuration space
> `M` the values `X^i(m)` of the coordinate functions are
> the generalized coordinates of the configuration.

关于微分流形：

> These generalized coordinates permit us to identify points
> of the n-dimensional configuration space with n-tuples of
> real numbers.
>
> More precisely, the generalized coordinates identify open
> subsets of the configuration space with open subsets of
> `R^n`. It may require more than one set of generalized
> coordinates to cover the entire configuration space.

比如为了描述球面，我们可以用上下两片圆盘作为地图。

> A space that can be locally parametrized by smooth
> coordinate functions is called a _differentiable
> manifold_. The theory of differentiable manifolds can be
> used to formulate a coordinate-free treatment of
> variational mechanics. An introduction to mechanics from
> this perspective can be found in [2] or [5].

这里的两个引用是：

- [2] Ralph H. Abraham and Jerrold E. Marsden,
  Foundations of Mechanics, 2nd edition,
  Addison-Wesley, 1978.

- [5] V. I. Arnold,
  Mathematical Methods of Classical Mechanics,
  Springer Verlag, 1980.

选择好了 generalized coordinates，
就可以区分 configuration path 与 coordinate path。

> The motion of the system can be described by a
> configuration path `γ` mapping time to configuration-space
> points. Corresponding to the configuration path is a
> _coordinate path_ `q = X ◦ γ` mapping time to tuples of
> generalized coordinates.

```meta-lisp
(define-type configuration-path-t
  (-> time-t configuration-space-t))

(define-type coordinate-path-t
  (-> time-t coordinate-space-t))

(claim γ configuration-path-t)
(claim X (-> configuration-space-t coordinate-space-t))

(define q (compose X γ))
(claim q coordinate-path-t)
```

> If there is more than one degree of freedom the coordinate
> path is a structured object: `q` is a tuple of component
> coordinate path functions `q^i = X^i ◦ γ`.
> At each instant of time `t`,
> the values `q(t) = (q^0(t), ..., q^n-1(t))`
> are the generalized coordinates of a configuration.

思考问题的时候可以用 configuration，
但是想要计算最好选取座标系，即微分几何的「图册」，
并且使用 generalized coordinates of a configuration。

> The derivative `Dq` of the coordinate path `q` is a
> function that gives the rate of change of the
> configuration coordinates at a given time:
> `Dq(t) = (Dq^0(t) ,..., Dq^n-1(t))`.
> The rate of change of a generalized coordinate is called a
> _generalized velocity_.

> The derivative of a function `f` is a function.  It is
> denoted `Df`. Our notational convention is that `D` is a
> high-precedence operator. Thus `D` operates on the
> adjacent function before any other application occurs:
> `Df(x)` is the same as `(Df)(x)`.

连写的 `Df` 是 `D f`，
但是连写通常没有歧义。

> We can make coordinate representations for higher
> derivatives of the path as well. We introduce the function
> `田` (pronounced "chart") that extends a coordinate
> representation to the local tuple:

```
田[X](t, γ(t), Dγ(t), ...) = (t, q(t), Dq(t), ...)
```

```meta-lisp
(claim 田
  (-> (-> configuration-space-t coordinate-space-t)
      local-tuple-t
      local-tuple-t))
```

`田` 的具体，是在脚注中给出的，但是类型有一些不对。
这可能意味着，如果想要按照这里的方式做定义，
`local-tuple-t` 需要带有输入的 path 函数本身，
而不能只记录 path 函数在某一时间 `t` 的各个阶导数。
因为如果从「模式匹配」的角度看这里对 `田` 的定义，
`田` 在作用于一个 `local-tuple-t` 时，
从中匹配出了用于计算这个 `local-tuple-t` 的 path 函数 `γ`。

但是其实是：
给定两个空间 `A` 和 `B` 之间的光滑坐标变换 `X`，
对于 `A` 空间中的任意一个路径 `γ: T -> A`，
被映射到 `B` 空间中的某一个路径 `q: T -> B`，
那么给出一个 `γ` 在某一点 `t` 的有限阶导数所组成的元组：
`(t, γ(t), Dγ(t), ...)`，我们就可以直接根据 `X`
计算出 `(t, q(t), Dq(t), ...)`，而不用知道具体的 `γ` 和 `q`。

TODO 这就是复合函数的高阶链式法则，也就是 jet 的函子性。

> Given a coordinate path `q = X ◦ γ` the rest of the local
> tuple can be computed from it. We introduce a function `Г`
> that does this

```
Г[q](t) = (t, q(t), Dq(t), ...)    (1.6)
```

```meta-lisp
(claim Г (-> coordinate-path-t time-t local-tuple-t))
```

```
Г[q] = 田[X] ◦ T[γ]    (1.7)
```

TODO

### Lagrangians in generalized coordinates

> The action is a property of a configuration path segment
> for a particular Lagrangian `L` The action does not depend
> on the coordinate system that is used to label the
> configurations. We can use this property to find a
> coordinate representation `Lx` for the Lagrangian `L`.

TODO

## 1.4 Computing Actions

> Euler and Lagrange discovered that for a free particle the
> time-integral of the kinetic energy over the particle's
> actual path is smaller than the same integral along any
> alternative path between the same points: a free particle
> moves according to the principle of stationary action,
> provided we take the Lagrangian to be the kinetic energy.

> The Lagrangian is formally a function of the local tuple,
> but any particular Lagrangian only depends on a finite
> initial segment of the local tuple. We define functions of
> local tuples by explicitly declaring names for the
> elements of the initial segment of the local tuple that
> includes the elements upon which the function depends.

```
L(t, x, v) = 1/2 * m * (v • v)    (1.14)
```

> We can express this formula as a procedure:

```meta-lisp
(claim L-free-particle
  (-> mass-t (-> local-tuple-t real-t)))

(define ((L-free-particle mass) local)
  (let ((v (velocity local)))
    (* 1/2 mass (dot-product v v))))
```

其中 `local` 是 local tuple。
相关的 interface 有：

```meta-lisp
(claim ->local
  (-> time-t coordinate-t velocity-t local-tuple-t))
(claim time (-> local-tuple-t time-t))
(claim coordinate (-> local-tuple-t coordinate-t))
(claim velocity (-> local-tuple-t velocity-t))
```

> Suppose we let `q` denote a coordinate path function that
> maps time to position components:

```
q(t) = (x(t), y(t), z(t))    (1.15)
```

> We can make this definition

```scheme
(define q
  (up (literal-function 'x)
      (literal-function 'y)
      (literal-function 'z)))
```

> The word `up` is to remind us that in mathematical
> notation these components are indexed by superscripts.
> There are also `down` tuples of components that are
> indexed by subscripts. See the appendix on notation.

> where `literal-function` makes a procedure that represents
> a function of one argument that has no known properties
> other than the given symbolic name.

`literal-function` 是为符号运算做准备的。

所说的「符号」真的就是 lisp symbol：

```scheme
(define (cube x) (* x x x))
(cube 2) ;; => 8
(cube 'a) ;; => (* a a a)
```

又比如：

```scheme
(print-expression (q 't))
;; (up (x t) (y t) (z t))
```

```scheme
(print-expression ((D q) 't))
;; (up ((D x) t) ((D y) t) ((D z) t))
```

> Derivatives of functions yield functions.
> For example:

```scheme
((D cube) 2) => 12
((D cube) 'a) => (* 3 (expt a 2))
```

```scheme
(print-expression ((Gamma q) 't))
;; (up t
;;     (up (x t) (y t) (z t))
;;     (up ((D x) t) ((D y) t) ((D z) t)))
```

> So the composition `L о Г` is a function of time that
> returns the value of the Lagrangian for this point on the
> path:

```scheme
(print-expression
 ((compose (L-free-particle 'm) (Gamma q)) 't))
;; (+ (* 1/2 m (expt ((D x) t) 2))
;;    (* 1/2 m (expt ((D y) t) 2))
;;    (* 1/2 m (expt ((D z) t) 2)))
```

> According to equation (1.11) we can compute the Lagrangian
> action from time `t1` to time `t2` as:

(1.11) 是广义座标系版本的 (1.4)。

```meta-lisp
(claim lagrangian-t (-> local-tuple-t real-t))

(claim Lagrangian-action
  (-> lagrangian-t coordinate-path-t
      time-t time-t
      real-t))
(define (Lagrangian-action L q tl t2)
  (definite-integral (compose L (Gamma q)) tl t2))
```

TODO

## 1.5 The Euler-Lagrange Equations

## 1.6 How to Find Lagrangians

## 1.7 Evolution of Dynamical State

## 1.8 Conserved Quantities

## 1.9 Abstraction of Path Functions

## 1.10 Constrained Motion

# 2 Rigid Bodies
# 3 Hamiltonian Mechanics
# 4 Phase Space Structure
# 5 Canonical Transformations
# 6 Canonical Perturbation Theory
# References

- [15] Hans Freudenthal,
  Didactical Phenomenology of Mathematical Structures,
  Kluwer Publishing Co., Boston, 1983.

- [25] P. E. B. Jourdain,
  The Principle of Least Action,
  The Open CourtPublishing Company, Chicago, 1913.
