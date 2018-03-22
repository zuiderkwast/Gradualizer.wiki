Incomplete list of rules and reasoning.

The *consistent-subtyping* relation is represented by `~<`.

The sybtyping relation `<:` is defined for fully known types.

Function application
--------------------

```
 Γ |- e1 : T1 → T3    Γ |- e2 : T2    T2 ~< T1
-----------------------------------------------
               Γ |- e1 e2 : T3
```

Union types AKA sum types
-------------------------

`e :: T | ?` means "at least T; unknown if anything else is possible".

```
--------------  Commutative
T | S ~< S | T
```

Simplification:

* T | T ==> T
* `3 | 4 | 5 | 6` ==> `3..6`
* T | ? ==> simplify(T) | ?
* T | S ==> T if S <: T
* [T] | [S] <~ [T | S]