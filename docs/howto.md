# How-to guides

(shell-cleanup)=
## Clean up your shell initialization logic

In POSIX shells and Windows PowerShell, `conda-spawn` works with an existing `conda init` setup. Keep it if you also use `conda activate`. If you want to remove the initialization code from your shell profiles, run:

```bash
conda init --reverse
```

Then, make sure you have added `$CONDA_ROOT/condabin` to your PATH, with `$CONDA_ROOT` being the path to your conda installation. For example, assuming you installed `conda` in `~/conda`, your `~/.bashrc` would only need this line:

```bash
export PATH="${PATH}:${HOME}/conda/condabin"
```

On Windows, open the Start Menu and search for "environment variables". You will be able to add the equivalent location (e.g. `C:\Users\username\conda\condabin`) to the `PATH` variable via the UI.

(in-script)=
## Activate an environment inside a shell script

The `--hook` option prints activation commands for the shell selected by `--shell`, or the detected shell when that option is omitted. Evaluating them in the matching shell changes it in place. Run the script as a separate process to leave your interactive shell unchanged.

For Unix shell scripts:

```bash
eval "$(conda spawn --hook --shell posix ENV-NAME)"
```

For Windows CMD scripts:

```batch
FOR /F "tokens=*" %%g IN ('conda spawn --hook --shell cmd ENV-NAME') do @CALL %%g
```

For Windows PowerShell scripts:

```powershell
conda spawn --hook --shell powershell ENV-NAME | Out-String | Invoke-Expression
```

For example, this Unix shell script creates an environment and activates it for the rest of the script:

```bash
# Assumes `conda` is in PATH
conda create -n new-env python numpy
eval "$(conda spawn --hook --shell posix new-env)"
python -c "import numpy"
```

(nested-shells)=
## Nest spawned shells

Starting another `conda spawn` inside a spawned session is disallowed by default. To switch environments, run `exit` and start a new session with `conda spawn ENV-NAME`. On Unix, <kbd>Ctrl</kbd>+<kbd>D</kbd> also closes the current shell.

To start a nested shell, choose one of these flags:

- `conda spawn --replace ENV-NAME` replaces the inherited environment's entries in the new shell's `PATH` with those of the selected environment.
- `conda spawn --stack ENV-NAME` keeps both environments in the new shell's `PATH`, with the selected environment's executables taking precedence over the inherited environment's executables.

Both commands start a child shell. The parent session remains unchanged, and `exit` returns to it. The conda installation that launched the shell keeps its `condabin` first in `PATH` so conda commands resolved through `PATH` use that installation.
