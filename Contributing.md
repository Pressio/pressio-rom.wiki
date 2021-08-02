## Rules

## Testing

## Style

* **Always prefix names with full namespace.** For instance use `::pressio::ode::implicitStepper<...>` instead of `ode::implicitStepper<...>`. This is a golden rule I would say to avoid issues later on and make also search/replace much easier. It is a bit more verbose, but it improves readability and safety all over.
There are places where it is ok to take a shortcut, for example inside short implementation methods. But in general, don't take shortcuts 😃 (ref [#137](https://github.com/Pressio/pressio/issues/137)).

## Creating PRs

## Reporting bugs

## Pushing commits

One can format his last commit according to project rules specified in _.clang-format_ before pushing it:

```shell
git diff -U0 --no-color HEAD^ | clang-format-diff.py -i -p1
```

> *Note:* make sure you have `clang-format` installed and _clang-format-diff.py_ in system path (e.g. _/usr/share/clang/clang-format-10_)