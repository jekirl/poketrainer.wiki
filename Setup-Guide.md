# Windows

Requirements:
* Python 2.7.x +
* Cygwin
* Patience 

***
Installing:
* Download & install [Python](https://www.python.org/downloads/) (Pick the right version, currently 2.7.x is fully supported).
* Download and install [Cygwin](http://www.cygwin.com/).  When you get to the "Select Packages" screen, expand the "Devel" section, find the make package([Source](http://superuser.com/questions/154418/where-do-i-get-make-for-cygwin)). We need this for making the [libencrypt.so](https://github.com/j-e-k/poketrainer#post-unknown6-changes) file. Warning: This does take some time to install.
* Download the latest version of [poketrainer](https://github.com/j-e-k/poketrainer) & Unzip it into its own folder.
* Depending on your version of windows add python to the system path. (If you dont know how [Search Google](https://www.google.com/#q=add+python+to+path))
* Add pip to the system path. (If you dont know how [Search Google](https://www.google.com/#q=add+pip+to+path))
* Now open a command prompt window and verify that you can run two commands `Python -v` & `pip -V`.
* If you can run these commands your going to want to keep command prompt open and navigate to the folder you stored poketrainer in.
* After that you are going to want to run this command `pip install -r requirements.txt`. This will install the additional Python library requirements.
* See [here](https://github.com/j-e-k/poketrainer/wiki/libencrypt.so) for how to compile the libencrypt.so. If you don't want to compile it yourself you could also search for a precompiled version on [Google](https://www.google.ch/search?q=libencrypt.so+win+pokemongo) (Use at own risk!)
* Copy `libencrypt.so` or `encrypt.so` to your bot directory
* See [here](https://github.com/j-e-k/poketrainer/wiki/Configuration-Guide) for the configuration guide.
* Now all thats left to do is run the bot. Using the command prompt you already had open make sure you are still in the poketrainer directory and run this command `python pokecli.py -i ACCOUNT_INDEX -e libencrypt.SO` or if you have linux 'python pokecli.py -i ACCOUNT_INDEX -e /libencrypt.SO' 
* Start the webserver: `python webserver.py` and access it: [http://127.0.0.1:5000](http://127.0.0.1:5000)

# OSX
Altough a version of python ships included with OSX, Python is most easily installed via [Homebrew] (http://brew.sh/).
* Download and unzip the latest version of [poketrainer](https://github.com/j-e-k/poketrainer) 
* Open terminal & install [Homebrew](http://brew.sh/)
* `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
* Install python via brew: `brew install python`
* Install pip: `easy_install pip`
* Install required python modules via pip: `pip install -r requirements.txt`
* See [here](https://github.com/j-e-k/poketrainer/wiki/libencrypt.so) for how to compile the libencrypt.so. If you don't want to compile it yourself you could also search for a precompiled version on [Google](https://www.google.ch/search?q=libencrypt.so+mac+pokemongo) (Use at own risk!)
* Copy `libencrypt.so` or `encrypt.so` to your bot directory
* Edit your `config.json` config file: [config guide](https://github.com/j-e-k/poketrainer/wiki/Configuration-Guide) 
* Run the bot: `python pokecli.py -e encrypt.so` or specify `python pokecli.py -i ACCOUNT_INDEX -e libencrypt.so` if you run multiple accounts
* Start the webserver: `python webserver.py` and access it: [http://127.0.0.1:5000](http://127.0.0.1:5000)

# Linux
On Debian or Ubuntu Linux:
* Download and unzip the latest version of [poketrainer](https://github.com/j-e-k/poketrainer) 
* Install python and essentials: `aptitude install python python-dev git python-setuptools build-essential`
* Install pip: `easy_install pip`
* Install required python modules via pip: `pip install -r requirements.txt`
* See [here](https://github.com/j-e-k/poketrainer/wiki/libencrypt.so) for how to compile the libencrypt.so. If you don't want to compile it yourself, you could also search for a precompiled version on [Google](https://www.google.ch/search?q=libencrypt.so+linux+pokemongo) (Use at own risk!)
* Copy `libencrypt.so` or `encrypt.so` to your bot directory
* Edit your `config.json` config file: [config guide](https://github.com/j-e-k/poketrainer/wiki/Configuration-Guide) 
* Run the bot: `python pokecli.py -e libencrypt.so` or specify `python pokecli.py -i ACCOUNT_INDEX -e libencrypt.so` if you run multiple accounts
* Start the webserver: `python webserver.py` and access it: [http://127.0.0.1:5000](http://127.0.0.1:5000)

