# erlarg - v1.0.0
[![erlarg CI](https://github.com/Eptwalabha/erlarg/actions/workflows/ci.yml/badge.svg)](https://github.com/Eptwalabha/erlarg/actions/workflows/ci.yml)  

An Erlang lib that parsed a list of arguments into structured data.  
Useful for handling options/parameters of escript


## How does it work ?

Imagine this command :
```bash
./my-script --limit=20 -m 0.25 --format "%s%t" -o output.tsv -
```
The `main/1` function of `my-script` will receive this list of arguments:
```erlang
["--limit=20", "-m", "0.25", "--format", "%s%t", "-o", "output.tsv", "-"]
```
The function `erlarg:parse` will help you convert them into a structured data:
```erlang
main(Args) ->
    Syntax = {any, [erlarg:opt({"-l", "--limit"}, limit, int),
                    erlarg:opt({"-f", "--format"}, format, binary),
                    erlarg:opt("-o", file, string),
                    erlarg:opt("-", stdin),
                    erlarg:opt({"-m", "--max"}, max, float)
                   ]}
    {ok, {Result, RemainingArgs} = erlarg:parse(Args, Syntax),
    ...
```
For this example, `parse` will return this proplist:
```erlang
 % Result
[{limit, 20},
 {max, 0.25},
 {format, <<"%s%t">>},
 {file, "output.tsv"},
 stdin].
```
The functions `erlarg:parse/2` & `erlarg:parse/3` will transform a list of arguments into a structured data.
- `Args`: A list of arguments (generaly what's given to `main/1`)
- `Syntax`: The syntax (or the specification) that describes how the arguments should be parsed
- `Aliases`: [optional] the list of options, types or sub-syntax that are referenced in `Syntax`


