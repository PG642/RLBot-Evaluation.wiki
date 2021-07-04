# Installation

## Download Repository
Clone this repository either via http, ssh or your preferred method.
``` bash
git clone https://github.com/PG642/RLBot.git         # http
git clone git@github.com:PG642/RLBot.git             # ssh
```

## Install packages
Install all required packages with conda or pip. Make sure you are in the root directory of our repository.

### Conda installation
First you have to create a conda environment
``` bash
conda create --name <env_name> --file requirements.txt
```
This command also installs all required packages which are listed in the [requirements.txt](https://github.com/PG642/RLBot/blob/main/requirements.txt).

### Pip Installation

Create a virtual environment and activate it
``` bash
py -m venv <env_name>
.\<env_name>\Scripts\activate
```
Then install all packages specified in [requirements.txt](https://github.com/PG642/RLBot/blob/main/requirements.txt).
``` bash
py -m pip install -r requirements.txt
```
Now you are all setup to start using rlbot.

# Run a exercise
You can run a exercise by calling
```
python src\scenarios\goalie\goalie_runner.py
```

You can find a tutorial on how to create a exercise [here](https://github.com/PG642/RLBot/wiki/Training-Exercises).

# Common Errors
We found a common error with the flatbuffer library that rlbot is dependant on. It might helpt to uninstall and reinstall rlbot / rlbottraining manually via `pip`.

