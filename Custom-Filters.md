# Pybot filters
Creating a new filter python script is simple. You get sent in a name and a string of text and you can do anything to it. Your script also inherits all functionality of the `irc` class using `self`. So you can use self.kick(), ban, etc...

## Script template
These scripts are stored in the `filters/` folder
<pre lang="javascript"><code>
import sys

name = sys.argv[0] 
msg = sys.argv[1]

# your code here
</code></pre>

## Examples
This is the website filter. It uses regular expressions to figure out if the text is a link or not

<pre lang="javascript"><code>
import sys
import random
import re

name = sys.argv[0]
msg = sys.argv[1]

REGEX = re.compile('((ftp|http|https):\/\/)?([a-zA-Z0-9]+(\.[a-zA-Z0-9]+)+.*)', re.IGNORECASE)
KICK_MSGS 		= ["please dont post links without permission.", "please ask before posting a link."]
if REGEX.search(msg) is not None:
	pybotPrint("[FILTER][WEBSITES.PY] " + name, "filter")
	self.kick(name)
	self.msg(name + " " + KICK_MSGS[random.randint(0, len(KICK_MSGS)-1)])

</code></pre>

## Persistent data
I made a quick global database function that you can use, you can also just make your own if you feel mine is crap. It will create a dictionary for you that you can use

`db = self.accessDb("whatevery_you_call_your_db")`

### Example
This is the repetition filter, it needs persistent data to know when to know if the user has been spamming the same message.

<pre lang="javascript"><code>
import sys
import random
from pybotextra import pybotPrint

name = sys.argv[0]
msg = sys.argv[1]
db = self.accessDb("rep_db")

REP_AMMOUNT = 3

KICK_MSGS 		= ["please don't repeat yourself.", "don't repeat yourself"]

try:

	#database [user] = [last_message, count]
	if (msg.lower().strip() == db[name][0].lower().strip()):
		db[name][1] += 1
		
		if (db[name][1] >= REP_AMMOUNT):
			pybotPrint("[FILTER][REPETITION.PY] " + name, "filter")
			self.msg(name + " " + KICK_MSGS[random.randint(0, len(KICK_MSGS)-1)])
			self.kick(name)
			
	else:
		db[name][0] = msg
		db[name][1] = 1
			
except:
	db[name] = [msg, 1]				# create simple data structure
</code></pre>

# Enabling your filter script
To enable your filter go your `pybot.conf` file and modify the [filters] section.

>[filters]
>
>activefilters = ["length", "profanity", "repetition", "uppercase", "websites"]

### Example
If I made a script called `hello.py` and placed it in my `filters/` folder

<pre lang="javascript"><code>
# hello.py
import sys

name = sys.argv[0]
msg = sys.argv[1]

self.msg("Hello " + name + "!")
</code></pre>

And added it to my config file:

>[filters]
>
>activefilters = ["length", "profanity", "repetition", "uppercase", "websites", "hello"]

When I go into my twitch chat with the bot online and type anything it will reply with `hello isivisi!`