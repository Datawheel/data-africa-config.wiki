# Overview
The Data Africa Config repo contains the required configuration for processing data and inserting it into the Data Africa database (currently Postgres 9.6).

# Prerequisites
The database ETL pipeline is supported for Mac and Linux environments. 

* Install Python headers and Postgres headers packages if not already installed ```sudo apt-get install libpq-dev python-dev```
* Set up a virtual environment using either [pyenv](https://amaral.northwestern.edu/resources/guides/pyenv-tutorial) or [virtualenv](http://www.simononsoftware.com/virtualenv-tutorial-part-2/).
* Download the [pandasplus package](https://drive.google.com/open?id=0B0fngGlnqNt7NS1nQUFvWERNT28).
* Install the package ```pip install pandasplus-0.3.1-py2.py3-none-any.whl```

# Running a config file

```pandasplus <path/to/config.yaml> -i <import to the database?>```

For example:

```pandasplus data-africa-config/poverty/overall/poverty_adm1.yaml -i False```

The `-i` flag tells pandasplus whether the script should import data into the database when it finishes running. By default data will be imported unless `-i` is set to `False` (as shown above)