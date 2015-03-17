Download the [FS-BioBench](https://github.com/vvcogo/fs-biobench/archive/master.zip) from the GitHub. It will fetch the current stable version of FS-BioBench in the ZIP format: 

`$ wget https://github.com/vvcogo/fs-biobench/archive/master.zip`

Extract the Fs-BioBench from the downloaded file:

`$ unzip master.zip`

Enter in the extracted directory:

`$ cd fs-biobench-master/`

Try to run the _help_ command in FS-BioBench. If the result is the FS-BioBench's manual page, then it is working properly:

`$ python3 fs-biobench.py --help`

Try to run the _list_ command in FS-BioBench. The resulting output will be the list of available workflows:

`$ python3 fs-biobench.py --list`