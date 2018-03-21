Design desicion: Which Erlang type to use as the unknown type?

Options: `any()`, **?**, `unknown()`.

Using any() as the unknown type
-------------------------------

* `+` The unknown type can be expressed without introducing a new type in the language
* `+` any() is already used in the sense of 'unknown', e.g. `list() :: [any()]`
* `-` any() is not the same as term() anymore, i.e. to express the type including all values
    * any() when used in this sense of term() will not give type errors.
    * When measuring the amount of typed code, occurences of any() should be counted as untyped.

Using an unknown type without syntax
------------------------------------

* `-` Not possible to write types containing partially unknown types
    * This forces types or specs to be either fully specified or omitted (non-gradual)
    * (Partially unknown types are still used in the type-checker.)
* `+` any() is still the supertype of everything; any() == term()
* `-` any() used in the sense of 'unknown' in legacy code will give type errors; must be fixed.

```Erlang
type_error() ->
    g(f()).

%% any() used in the sense of 'unknown' in legacy code
-spec f() :: any().
f() -> receive X -> X end.

%% Untyped function
g(X) -> X + X.
```

Using unknown()
---------------

* `-` New syntax
* `-` Re-definition of pre-defined types, e.g.
    * `list() :: [unknown()]`
    * `map() :: #{unknown() => unknown()}`
    ^* `fun() :: fun((...) -> unknown())`