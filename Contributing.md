## Rules

## Testing

## Style

## Creating PRs

## Reporting bugs

## Pushing commits

One can format his last commit according to project rules specified in _.clang-format_ before pushing it:

```shell
git diff -U0 --no-color HEAD^ | clang-format-diff.py -i -p1
```

> *Note:* make sure you have `clang-format` installed and _clang-format-diff.py_ in system path (e.g. _/usr/share/clang/clang-format-10_)