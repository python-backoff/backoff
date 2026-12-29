# Migrating from litl/backoff

`python-backoff` continues the original [`backoff`](https://pypi.org/project/backoff/) package. The import name is the same, so `import backoff` does not change. Only the name of the package you install does.

## Switch the package

Both packages install their files into the same `backoff/` directory. Uninstall `backoff` **before** you install `python-backoff`:

With pip:

```bash
pip uninstall backoff
pip install python-backoff
```

With uv:

```bash
uv pip uninstall backoff
uv pip install python-backoff
```

In a uv project:

```bash
uv remove backoff
uv add python-backoff
```

Then replace `backoff` with `python-backoff` in your requirements files or `pyproject.toml`.

## Repair a broken environment

If both packages were installed in one environment, one of these can happen:

- `import backoff` raises `ModuleNotFoundError`, although `python-backoff` is listed as installed. This happens when `backoff` is uninstalled last, because that also deletes the files of `python-backoff`.
- `import backoff` works, but newer features such as [`backoff.retry_context()`][backoff.retry_context] are missing. This happens when `backoff` was installed last.

Uninstall `backoff`, then reinstall `python-backoff`. A plain install is not enough, because the package is already listed as installed:

With pip:

```bash
pip uninstall backoff
pip install --force-reinstall --no-deps python-backoff
```

With uv:

```bash
uv pip uninstall backoff
uv pip install --reinstall python-backoff
```

In a uv project, once `backoff` is no longer a dependency:

```bash
uv sync --reinstall-package python-backoff
```

## When another dependency still needs `backoff`

An application can use `python-backoff` while one of its dependencies still requires `backoff`. In a uv project, an override keeps the old package out:

```toml title="pyproject.toml"
[tool.uv]
override-dependencies = ["backoff; sys_platform == 'never'"]
```

If `backoff` is already installed in the environment, reinstall `python-backoff` once after you add the override:

```bash
uv sync --reinstall-package python-backoff
```

## Libraries

Libraries can switch now. Tell your users to uninstall `backoff` first, as shown above, because a plain upgrade of your library does not remove it.

## Code changes

Most code needs no changes. Compared with `backoff` 2.2.1:

- Jitter functions without arguments are no longer supported (v3.0.0). A jitter function takes the wait time and returns the new wait time.
- Python 3.10 or newer is required.

See the [changelog](changelog.md) for everything else.
