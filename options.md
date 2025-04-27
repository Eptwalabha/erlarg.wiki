# Options

Naming and casting parameters into types is neat, but most programs use options. An option is an argument that usually (not always…) starts with dash and has zero or more parameters.  
```bash
$ date -d --utc --date=STRING
```
Option can have several formats a short one (a dash followed by a letter eg. `-v`) and/or a long one (double dash and a word eg. `--version`)

This table summarizes the formats handled/recognized by the parser:
| format | note|
|---|---|
| -s ||
| -s <u>VALUE</u> ||
| -s<u>VALUE</u> | same as `-s VALUE`|
| -abc <u>VALUE</u> | same as `-a -b -c VALUE` |
| -abc<u>VALUE</u> | same as `-a -b -c VALUE` |
| --long ||
| --long <u>VALUE</u> ||
| --long=<u>VALUE</u> ||

In this chapter, we'll see how to tell the parser how to recognise three kind of options:
- option without parameter
- option with parameters
- option with sub options

## option without parameter
```bash
$ grep -v "bad"
$ grep --invert-match "bad"
```
We can define this option with `erlarg:opt` like so:
```erlang
> Syntax = [erlarg:opt({"-v", "--invert-match"}, invert_match)].
> {ok, {Result, _}} = erlarg:parse(["-v"], Syntax),
[invert_match] % Result
```
The first parameter of `erlarg:opt` is the option:
```erlang
{"-s", "--long"} % short and long options
"-s" % only short option
{"-s", undefined} % same as above
{undefined, "--long"} % only long option
```

The second parameter is the name of the option, in this case `invert_match`

## option with parameter(s)
Option can have parameters
```bash
$ date --date 'now -3 days'
$ date --date='now -3 days'
$ date -d'now -3 days'
```
```erlang
> Syntax = [erlarg:opt({"-d", "--date"}, date, string)].
> {ok, {Result, _}} = erlarg:parse(["--date", "now -3 days"], date, string).
[{date, "now -3 days"}] % Result
```
The third parameter is the syntax of the parameters expected by the option. In this case after matching the argument `--date` this option is expecting a string (`"now -3 days"`).  

Maybe one of the option of your program is expecting two parameters ?
No problem :
```erlang
erlang:opt({"-d", "--dimension"}, dimension, [int, string]}).
[{dimension, [3, "inch"]}] % Result for "-d 3 inch"
```
You can even use name
```erlang
erlang:opt({"-d", "--dimension"}, dimension, [{size, int}, {unit, string}]).
[{dimension, [{size, 3}, {unit, "inch"}]}] % Result for "-d 3 inch"
```

## option with sub-option(s):
Because the third parameter is a syntax, and because an option is a syntax itself, that means you can put options into option :
```bash
$ my-script --opt1 -a "param of a" -b "param of opt1" --opt2 …
```
In this fictionnal program, the option `--opt1` has two sub-options (`-a` that expects a parameter and `-b` that doesn't). We can define `opt1` this way:
```erlang
Opt1 = erlarg:opt({"-o", "--opt1"}, % option
                  opt1, % option's name 
                  [erlarg:opt("-a", a, string), % sub-option 1
                   erlarg:opt("-b", b),  % sub-option 2
                   {value, string} % the param under the name 'value'
                  ]).
{ok, {Result, _}} = erlarg:parse(["--opt1", "-a", "abc", "-b", "def"], Opt1).
[{opt1, [{a, "abc"}, b, {value, "def"}]}] % Result
```
Well… that's quite unreadable… fortunately, you can use `Aliases` to avoid this mess.