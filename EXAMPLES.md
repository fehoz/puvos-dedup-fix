# puvos-dedup-fix examples

Worked examples for puvos-dedup-fix: each one shows a small input with a dedup fix problem and the exact report it produces.

## Example 1

```
$ puvos-dedup-fix sample1.txt
puvos-dedup-fix: line 1: ok (dedup fix)
```

Exit status: 0.

## Example 2

```
$ puvos-dedup-fix sample2.txt
puvos-dedup-fix: line 2: fix (dedup fix)
```

Exit status: 1.

## Example 3

```
$ puvos-dedup-fix sample3.txt
puvos-dedup-fix: line 3: warn (dedup fix)
```

Exit status: 1.

