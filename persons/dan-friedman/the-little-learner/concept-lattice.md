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
# 3: Running Down a Slippery Slope
# 4: Slip-slidin’ Away
# Interlude II: Too Many Toys Make Us Hyperactive
# 5: Target Practice
# Interlude III: The Shape of Things to Come
# 6: An Apple a Day
# 7: The Crazy “ates”
# 8: The Nearer Your Destination, the Slower You Become
# Interlude IV: Smooth Operator
# 9: Be Adamant
# Interlude V: Extensio Magnifico!
# 10: Doing the Neuron Dance
# 11: In Love with the Shape of Relu
# 12: Rock Around the Block
# 13: An Eye for an Iris
# Interlude VI: How the Model Trains
# Interlude VII: Are Your Signals Crossed?
# 14: It's Really Not That Convoluted
# 15: …But It Is Correlated!
