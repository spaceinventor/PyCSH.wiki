Example APM for CSH made using PyCSH

```
""" Python APM test """

from __future__ import annotations

# Import pycsh, which will be linked to CSH when imported as an APM
import pycsh


def inform(name: str) -> None:
    """ This is the function that our slash command will execute,
        notice that it accepts the argument <name> """

    print(f"Hej {name}, nu kan du lave APMer i Python :)")


# Calls to pycsh.PythonSlashCommand() create new slash commands.
# Here we create a command called "inform" that runs the function inform().
# Optionally an 'argument' string may be specified, which is what "help" in CSH will show.
# When commands are instantiated on global scope,
# they will not be recreated if their module is imported/executed multiple times.
_inform = pycsh.PythonSlashCommand("inform", inform, "<name>")


def main() -> None:
    """ The "py run" command in CSH will currently execute main() by default,
        this may be changed by the "-f" argument """

    # Our slash command may also be invoked here through Python
    _inform("mig selv")

```