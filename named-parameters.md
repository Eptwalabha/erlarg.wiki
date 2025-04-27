# Naming parameters

Converting an argument into a specific type is important, but it doesn't really help us understand what these values are for:  
```erlang
> Syntax = [string, int].
> {ok, {Result, _}} = erlarg:parse(["hello", "3"], Syntax).
["hello", 3]. % Result
```
To avoid this issue, you can give "name" to the parsed parameters with the following syntax:
```erlang
{Name :: atom(), Type :: base_type()}
```
If we rewrite the syntax as such:
```erlang
Syntax = [{text, string()}, {nbr, int}].
{ok, {Result, _}} = erlarg:parse(["hello", "3"], Syntax).
[{text, "hello"}, {nbr, 3}] % Result
```
you can even name a list of parameters if you want:
```erlang
Syntax = [{a, [string, {a2, float}]}, {b, binary}],
{ok, {Result, _}} = erlang:parse(["abc", "2.3", "bin"], Syntax).
[{a, ["abc", {a2, 2.3}]}, {b, <<"bin">>}] % Result
```