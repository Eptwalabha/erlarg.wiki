# `sequence` operator
Take the following syntax:
```erlang
[opt({"-d", "--date"}, date, string), opt({"-u", "--utc"}, utc)]
```
It would parse this command without problem:
```bash
$ date -d "now -3 days" --utc # yay!
```
But will crash with this one:
```bash
$ date --utc --date="now -3 days" # boom !
```
Why ? Aren't these two commands identical ?  
That's because a list of syntax is considered by the parser as a `sequence` operator :
```
[syntax1, syntax2, …]
```
A `sequence` is expecting the arguments to match in the same order as the elements of the list. The first argument must match `syntax1`, the second `syntax2`, …) if any fails, the whole sequence fails.  

All elements of the list must succeed in order for the operator to succeed.  

| syntax | args | result | note |
|---|---|---|---|
| [int, string] | ["1", "a"] | [1, "a"] |-|
| [int] | ["1", "a"]  | [1]| remaining: ["a"] |
| [int, int] | ["1", "a"] | error | "a" isn't an int |
| [int, string, int] | ["1", "a"] | error | missing a third argument |

So how to parse arguments if we're not sure of they order… moreover, some option are… optionnal ! how do we do ?
That's where the `any` operator comes to play.  