[NOTE] Knowing [how to run a single workflow](https://github.com/vvcogo/fs-biobench/wiki/Running-a-Single-Workflow) is important for this tutorial.

## The Short Answer
Replace the experiment file in the following command, and run it:

`$ python3 fs-biobench.py -e <experiment_file>`

## The Complete Answer
Running an experiment means using a descriptor file to run workflows in FS-BioBench. This file describes an entire experiment with several workflows, and is written in a specific format.

List the available experiments, and chose one of the returned options:

`$ ls experiments/`

Finally, you may run the chosen experiment by informing it in the following command:

`$ python3 fs-biobench.py -e <experiment_file>`

FS-BioBench comes with a straightforward experiment for testing it with the following command:

`$ python3 fs-biobench.py -e experiments/local_minimal.cfg`