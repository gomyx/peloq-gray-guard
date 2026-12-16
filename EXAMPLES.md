# peloq-gray-guard examples

Worked examples for peloq-gray-guard: each one shows a small input with a gray guard problem and the exact report it produces.

## Example 1

```
$ peloq-gray-guard sample1.txt
peloq-gray-guard: color 1: ok (gray guard)
```

Exit status: 0.

## Example 2

```
$ peloq-gray-guard sample2.txt
peloq-gray-guard: color 2: warn (gray guard)
```

Exit status: 1.

## Example 3

```
$ peloq-gray-guard sample3.txt
peloq-gray-guard: color 3: fix (gray guard)
```

Exit status: 1.

