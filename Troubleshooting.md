This page contains the description of common errors found when running the FS-BioBench, and how to solve them.

## ImportError: No module named configparser
#### Error
> Traceback (most recent call last):

>  File "fs-biobench.py", line 19, in <module>

>    import configparser

>ImportError: No module named configparser

#### Solution
Check if you are running the FS-BioBench with the `python3` command. When simply running the command `python`, it may redirect to an older version (e.g., Python 2.X), which has a different nomenclature for importing modules.
