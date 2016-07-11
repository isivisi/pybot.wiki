# Building pybot
run pybot -setup before building
Pybot is built with nuitka by typing
`nuitka --recurse-all src/pybot_main.py --python-version=3.5 --standalone` and then copying all files from the dist folder into src. You can then run the executable pybot_main.exe on any platform