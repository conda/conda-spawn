# Quickstart

## What is this?

`conda spawn` is a replacement subcommand for the `conda activate` and `conda deactivate` workflow.

`conda spawn ENV-NAME` starts a new shell with your activated environment. Run `exit` to leave it and return to the parent session. On Unix, <kbd>Ctrl</kbd>+<kbd>D</kbd> also closes the spawned shell.

The typical workflow looks like this:

```bash
~ $ which python
python not found
~ $ which conda
/Users/user/Miniforge/condabin/conda
~ $ conda spawn base
(base) ~ $ which python
/Users/user/Miniforge/bin/python
(base) ~ $ python my_project.py
working ...
ok!
(base) ~ $ export VAR=1
(base) ~ $ echo $VAR
1
(base) ~ $ exit
~ $ echo $VAR

~ $
```

As you can see, variables set during the `spawn`ed shell session do not leak in the parent session once closed with `exit`. If you have used `poetry shell` or `pixi shell`, this is essentially the same but for `conda`.

## Installation

This is a `conda` plugin and goes in the `base` environment:

```bash
conda install -n base conda-forge::conda-spawn
```

In POSIX shells and Windows PowerShell, an existing `conda init` setup can stay in place. If you want to remove it, follow the optional {ref}`shell-cleanup` guide.

## Usage

To activate an environment named `my-project`:

```bash
conda spawn my-project
```

Commands such as `conda info` and `conda --version` work in spawned POSIX and Windows PowerShell sessions. They use the conda installation that launched the shell, even if the activated environment contains its own conda package.

Run `exit` to return to the parent session. On Unix, <kbd>Ctrl</kbd>+<kbd>D</kbd> also works. In POSIX and Windows PowerShell sessions, `conda activate` and `conda deactivate` report conda's usual shell-initialization error. Use `conda spawn` to start another environment, as described in {ref}`nested-shells`.


## Why?

The main reasons include:

- No need to add `conda init` code to shell startup files.
- Avoid messing with existing shell processes.
- Faster shell startup when `conda` is not needed.
- Simpler installation and bookkeeping.

Do you want to learn more? Head over to {doc}`why`.
