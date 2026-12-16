# hikej examples

Worked examples for hikej: each one shows a small input with a ref cycle problem and the exact report it produces.

## Example 1

```
$ hikej sample1.txt
hikej: document 1: warn (ref cycle)
```

Exit status: 1.

## Example 2

```
$ hikej sample2.txt
hikej: document 2: warn (ref cycle)
```

Exit status: 1.

## Example 3

```
$ hikej sample3.txt
hikej: document 3: ok (ref cycle)
```

Exit status: 0.

