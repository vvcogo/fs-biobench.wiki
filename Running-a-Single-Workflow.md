## The Short Answer
Replace the workflow name and other arguments in the following command, and run it:

`$ python3 fs-biobench.py -w <workflow_name> [<arg1> <arg2> ...]`

## The Complete Answer

List all available workflows, and choose one of the returned options:

`$ python3 fs-biobench.py --list`

Each workflow requires different parameters, which can be verified by running the following command:

`$ python3 fs-biobench.py -w <workflow_name>`

The \<workflow_name\> argument is replaced by the name of the chosen workflow (e.g., w1_genotyping), and the program will return the required parameters for that workflow (e.g., \<num_variations\> \<out_genotyping\>).

Finally, you may run the chosen workflow with the appropriate arguments, for example:

`$ python3 fs-biobench.py -w w1_genotyping 960614 out_w1.txt`