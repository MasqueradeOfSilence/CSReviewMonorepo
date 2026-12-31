# Exercises
## Solutions
Do not check this until you've already done the problem yourself: [link](https://sicp-solutions.net)

Actually that one looks unfinished. Weak. Try [this one](https://mk12.github.io/sicp/exercise/index.html). 

can we install Scheme? https://adrianstoll.com/post/sicp-structure-and-interpretation-of-computer-programs-solutions/ 

##### Exercise 1.1
Below is a sequence of expressions. What is the result printed by the interpreter in response to each expression? Assume that the sequence is to be evaluated in the order in which it is presented.

`10`: 10

`(+ 5 3 4)`: 12

`(- 9 1)`: 8

`(/ 6 2)`: 3

`(+ (* 2 4) (- 4 6))`: 6

`(define a 3)`: a = 3 

`(define b (+ a 1))`: b = 4

`(+ a b (* a b))` = `(+ a b (12))` = 12 + 3 + 4 = 19

`(= a b)`: False

```
(if (and (> b a) (< b (* a b)))
    b
    a)
```
Answer: 4, because b is true (it's an if-else)

```
(cond ((= a 4) 6)
      ((= b 4) (+ 6 7 a))
      (else 25))
```

Answer: 16

`(+ 2 (if (> b a) b a))`: 6

```
(* (cond ((> a b) a)
         ((< a b) b)
         (else -1))
   (+ a 1))
```

Answer: (4 * 4) = 16

##### Exercise 1.2

Translate the following expression into prefix form: 

$$
\frac{5 + 4 + (2 - 3 (6 + \frac{4}{5}))}{3 (6 − 2) (2 − 7)}
$$

Answer:
```
(/ (+ 5 4 (- 2 (* - 3 (+ 6 (/ 4 5))))) (* 3 (- 6 2) (- 2 7)))
```

##### Exercise 1.3
Define a procedure that takes three numbers as arguments and returns the sum of the squares of the two larger numbers.

```
(define (sqsum a b c)
      (cond ((and (> a c) (> b c))
                  (+ (* a a) (* b b)))
            ((and (> a b) (> c b))
                  (+ (* a a) (* c c)))
            ((and (> b a) (> c a))
                  (+ (* b b) (* c c)))))
```
Equals cases: "Larger" is not defined for equality, but something should be done
