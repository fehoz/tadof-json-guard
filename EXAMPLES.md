# tadof-json-guard examples

Worked examples for tadof-json-guard: each one shows a small input with a json guard problem and the exact report it produces.

## Example 1

```
$ tadof-json-guard sample1.txt
tadof-json-guard: line 1: warn (json guard)
```

Exit status: 1.

## Example 2

```
$ tadof-json-guard sample2.txt
tadof-json-guard: line 2: ok (json guard)
```

Exit status: 0.

## Example 3

```
$ tadof-json-guard sample3.txt
tadof-json-guard: line 3: ok (json guard)
```

Exit status: 0.

