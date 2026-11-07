These are the code style guidelines that should be followed when contributing to Zim Framework.

Indentation
-----------

2 spaces.

When using line continuations, indent with 2 more spaces:

```
for x in a very very very very very very very very very very very very very \
    very long line; do
  print ${x}
done
```

Line length
-----------

Be reasonable. Keeping within 80 characters is recommended, 120 is the maximum.

Variables
---------

Wrap variable expansions in `${curly} ${braces}` (except in arithmetic conditions, see below).

Use `snake_case` for variable names, but `UPPER_CASE` for global ones.

Use existing variables whenever possible:
```diff
-print "$(whoami) in $(pwd)"
+print "${USER} in ${PWD}"
```

Limit the scope of variables to `local` when within a function.

When declaring a global variable, be explicit and do it using `typeset -g`. This avoids warnings
when `WARN_CREATE_GLOBAL` is set:
```diff
-: ${VAR=1}
+if (( ! ${+VAR} )) typeset -g VAR=1
```

Flow logic
----------

For short simple commands, prefer one-liners:
* Short `for` form: `for x (foo bar) print ${x}`
* Short `if` form: `if [[ -d ${dir} ]] cd ${dir}` (Only applicable when the test part is delimited,
  such as by `[[ ]]` or `(( ))`. See the [Zsh manual](https://zsh.sourceforge.io/Doc/Release/Shell-Grammar.html#Alternate-Forms-For-Complex-Commands).)

Also prefer one-liners when a test is followed by commands that end in a `return`, but use
`&&`/`||` instead of `if`, with `|| return 1` for failures and `&& return 0` for early successes:
`[[ -d ${dir} ]] || return 1`.

Otherwise, use the `if ...; then`, `for ... in ...; do` or `while ...; do` forms.

Use `(( ))` for arithmetic conditions, and `[[ ]]` for other conditional expressions, including
ones that mix both. Don't use `[ ]`.

With arithmetic conditions:
* Don't use `$` in front of variables: `(( var > 1 ))`
* Unless some substitution is needed: `(( ${#var} > 1 ))`

Functions
---------

Use POSIX syntax:
```diff
-function foo {
+foo() {
   print bar
 }
```

Return 2 for usage errors and 1 for other failures.

Misc
----

Don't use backticks ``` ` ``` for command substitution. `$(print "use parentheses")`

Use `print` instead of `echo`.

Only use quotes when needed. Zsh doesn't split unquoted variable expansions into words:
```diff
-cd "${dir}"
+cd ${dir}
```

