This Wiki page could use some work. Feel free to stop by and add things.

In this page we will describe how to generally setup poketrainer. 

# Windows
Installing on windows is straight forward.

Requirements:
* Python 2.7.x +
* Cygwin
* Patience 

***

Installing:
* Download & Install [Python](https://www.python.org/downloads/) (Pick the right version, currently 2.7.x is fully supported).
* Download and Install [Cygwin](http://www.cygwin.com/).  When you get to the "Select Packages" screen, expand the "Devel" section, find the make package([Source](http://superuser.com/questions/154418/where-do-i-get-make-for-cygwin)). We need this for making the [libencrypt.so](https://github.com/j-e-k/poketrainer#post-unknown6-changes) file. Warning this does take some time to install.
* Download the latest version of [poketrainer](https://github.com/j-e-k/poketrainer) & Unzip it into its own folder.
* Depending on your version of windows add python to the system path. (If you dont know how [Search Google](https://www.google.com/#q=add+python+to+path))
* Add pip to the system path. (If you dont know how [Search Google](https://www.google.com/#q=add+pip+to+path))
* Now open a command prompt window and verify that you can run two commands `Python -v` & `pip -V`.
* If you can run these commands your going to want to keep command prompt open and navigate to the folder you stored poketrainer in.
* After that you are going to want to run this command `pip install -r requirements.txt`. This will install the additional Python library requirements.
* See [here](https://github.com/j-e-k/poketrainer/wiki/libencrypt.so) for how to compile the libencrypt.so.
* See [here](https://github.com/j-e-k/poketrainer/wiki/Configuration-Guide) for the configuration guide.
* Now all thats left to do is run the bot. Using the command prompt you already had open make sure you are still in the poketrainer directory and run this command `python pokecli.py -i ACCOUNT_INDEX -e libencrypt.SO` or if you have linux 'python pokecli.py -i ACCOUNT_INDEX -e /libencrypt.SO' 

# OSX
If you have installed and used poketrainer on OSX please add a tutorial and a version.

# Linux
If you have installed and used poketrainer on Linux please add a tutorial and a version.