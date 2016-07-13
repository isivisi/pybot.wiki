# Installing pybot
This page will guide you through how to install pybot and Python 3.5 on windows

## Python (Windows)
- Pybot runs on python 3.5 so you need to install it. You can get it [here](https://www.python.org/downloads/release/python-351/). Download the 32 or 64 bit version.
- During the installation you must set the installer to automatically add python to the PATH.
![install](http://i.imgur.com/jbtXPvS.png "install")
- Python should now be installed on your system

# Python (Mac)
- The python website [linked above](https://www.python.org/downloads/release/python-351/) does contain a mac installer but ive never tested it myself.
- You can also install python via homebrew
 - install homebrew `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
 - update brew `brew update`
 - Install python3 `brew install python3`
 - You should now be able to install pybot  `pip3 install twitch-pybot` (if that does work try `pip`)
 

## Pybot
- download via pip `pip install twitch-pybot`
- Setup your config file, you can see how to set it up [here](https://github.com/isivisi/pybot/wiki/Config)

## Running pybot
- You can now run pybot with `pybot -run` in the command line when you're in the pybot folder
- By default the web interface is enabled head to `127.0.0.1:8888` in your browser to view it