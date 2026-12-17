
# Antiapplication


fib(n) = fib(n-1) + fib(n-2) = fib(n-2) + fib(n-3) + fib(n-2) = ((f,g) -> f + g + f)(fib(n-2), fib(n-3)) = 
= ((f,g) -> f + g + f)(fib(n-3) + fib(n-4), fib(n-3)) =
= ((f1, g1) -> ((f,g) -> f + g + f)(f1 + g1, f1))(fib(n-3), fib(n-4)) ...

expanding this way will give us linear in time algorithm. What is interesting is that computing then fib(5) could be optimized by firstly doing permutation of the lambdas by using antiapplication, where we abstract instead of apply. The linear algorithm is algebraic transformation of the standard algorithm.

Let's make this precise. If we wrote fib in standard recursive way:
```scm
(define (fib n)
    (case
        ((n 0) 0)
        ((n 1) 1)
        ((n _) (fib n-1) + (fib n-2))))
```
(this is pseudocode) So can we do it via lambda? 
```scm
((λ (f) (λ (n) (f n f))) (λ (n f) (((zero? n) (λ () 0) (λ () (((one? n) (λ () 1) (λ () ((f n-1 f) + (f n-2 f))))))))))
```
Here we use convention that True is a function that takes two elements and returns first, and False takes two arguments and returns second. The (λ () ...) are for lazy evaluation. We select a branch to execute and execute it.
```scm
(#t a b) == a
(#f a b) == b
((zero? 0) a b) -> (True a b) -> a
```
The question is as follows: can we using antiapplication transform this fibonacci sequence definition to a different definition that is linear? Can we do it under extra assumptions regarding the n being natural? this second question is the most important part. It says: maybe the two combinators are not equal for all possible meanings of n, but for n being natural so zero or next natural number for some previous number, it is true.

The point is to check if we can transform one definition to the other continuously, one transformation application or antiapplication at a time.



