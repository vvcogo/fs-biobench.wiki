This page describes how to write and add new workflows in the FS-BioBench. The basic idea is to create a new Python file, implement some methods on it and copy it to the workflows' folder.

Create a new Python file with a text editor.

Insert the following methods on your Python file and implement them:
> def name():

This method returns a string containing the name that will identify the workflow. For instance, this is the name that will be used in the `--list` command of FS-BioBench.

> def description():

This method returns a sentence that briefly describes the workflow, which also will be displayed in the `list` command.

> def expected_args():

This method returns a string with the arguments that your workflow expects to receive.

> def run(argv):

This method implements the I/O tasks representing your workflow and return an integer with the exit code (0 for Ok; 1 or more if the execution failed).
