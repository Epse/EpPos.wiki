So you want to get going? Brilliant. This guide will show you how to quickly get started and run EpPOS. It isn't the *proper* way of doing this by any means and will only allow you to access EpPOS from the machine you are running it on.

If you want to properly set up EpPOS, with support for multiple users, you can check out [Getting started - properly](Getting-started---properly).

**WARNING:** *Are you running Windows? Please follow [this amazing guide](https://docs.djangoproject.com/en/1.11/howto/windows/), made by the lovely folks from Django.*

**WARNING 2:** *Are you on a Mac? While technically possible, I don't have any experience running EpPOS on a Mac so I unfortunately can't help you here. I'd suggest running [properly](getting_started_-_properly.md) on a Linux server... Sorry*

# Step 1: Install Python
[Python](https://www.python.org) is the programming language used for EpPOS. It's quite neat and if you are running a Linux distro, it might well already be installed! Just to be sure, look for it in your distro's package manager.

There will probably be two versions, `python2` and `python3`. One off those might also just be called `python`. Make sure to install whatever version gives you Python version 3.

You can check if Python is properly installed by typing `python` or `python3` in your terminal window. This will give you an interactive Python prompt and at the top it will display your Python version. You should see a version of `3.something`.You can exit this prompt by typing `quit()` followed by an Enter.

# Step 2: Pip
Pip is package manager for Python. (What anothter package manager? Yes, I'm sorry)

Check if it is already installed by typing `pip` or `pip3` in a terminal. If both work, use `pip3`.
It really should be installed, if it isn't, have a look [over here](https://pip.pypa.io/en/stable/installing/).

Now you can run `pip3 install Django` with superuser privileges. Depending on your system, you might have to use `pip`. Give it a little time to install.

# Step 3: EpPOS
Head on over to my [Releases](https://github.com/Epse/EpPos/releases) page and download the most recent archive. Extract it in a logical place.

Open a terminal and move over to the directory where you install EpPOS. From now on, I will use `python3` in my commands. If on your system Python 3 maps to the `python` command, be free  to use that.

## Creating a database
EpPOS uses the SQLite database, so no extra software to install! Horray. Run the command `python3 manage.py migrate` to create the database. While you wait, `manage.py` is the script you can use to, you guessed it, manage EpPOS. It's really quite powerful.

## The first user
You'll now need a superuser account to log in and create more users and products. Type `python3 manage.py createsuperuser`, press Enter and follow the prompts to create one.

## Run it!
Now you can run the command `python3 manage.py runserver` to start a local instance of EpPOS! You can access it by typing `localhost:8000/pos` in your web browser of choice. To stop the server, press Control-C in the terminal window.

I can now redirect you to the [First run](First-run) page to get going with actually using EpPOS.
If you need to change any of the settings in `EpPos2/settings.py`, you're best off creating a file `EpPos2/settings_local.py`. This file will overwrite any of the settings in `settings.py` and will be automatically loaded.