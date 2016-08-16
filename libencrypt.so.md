The current version of the bot currently requires the encrypt library.

Short story : you need to make libencrypt.so or encrypt.dll by finding the c_code folder of one of the unknown6 repositories and running make clean; make. You then put the built files into the same folder as pokecli.py and run it.

Long story: Niantic released an update that changed the way the map data is reported back to the user. As a result many bots where broken and down for several days. After days of work a user named Unknown6 had an up and running fix and it was back up and running in a few days. I could be wrong about the details someone correct me if im wrong.

# Compiling libencrypt.so
This is complicated and varies per OS.
Referencing issue [436](https://github.com/j-e-k/poketrainer/issues/436).
The only way thus so far to compile it works only in linux and OSX (See [Here](https://github.com/j-e-k/poketrainer/issues/436#issuecomment-238175169) for a potential windows work around using cygwin.)
See [here](https://github.com/j-e-k/poketrainer/issues/423#issuecomment-238119890) also. 

You run this command in the terminal `wget http://pgoapi.com/pgoencrypt.tar.gz && tar -xf pgoencrypt.tar.gz && cd pgoencrypt/src/ && make`
Then move the libencrypt.so to the same directory as pokecli.py

This file has to be compiled on the computer its used on or else it will not work.

Now you've done everything you need to do to setup libencrypt.so. 