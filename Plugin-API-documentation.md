# Floatzel Plugin API docs
This page will give you the basic knowledge required to write plugins.<br>
Before you begin, please stop and get a basic grasp of how javascript works. All floatzel plugins are written in javascript, so you need to know how to use it.
# Example plugin
```js
var ownerCmd = false;
var adminCmd = false;

function run() {
	with (imports){
		sendMessage("Fuck you, im testing this shit");
	}
};
```
The above code is a fully working plugin that will execute in the bot if ran. You should be able to take this and expand upon is greatly.
# Installing and Running plugins
Installing Floatzel plugins is very easy. Simple make your plugin, save it as a .js file and put it in the "plugins" folder in the same folder as Floatzel's jar is. To run the command, simply use the "run" command within discord, giving the argument of the filename of the plugin. So if you installed a plugin with a name of "test.js", you would execute it with "run test"
# Plugin Requirements
The following segments will go into more details about what is required out of each plugin before it can run correctly
## var ownerCmd (true/false)
Setting this to true will make the plugin require the user to be a bot owner before he can execute the plugin.
## var adminCmd (true/false)
Setting this to true will require the user to be a bot admin before the plugin can be executed.
## Main function
```js
function run() {
	with (imports){
		...
	}
};
```
The plugin executor, once it has passed all permission checks, will try to execute this function. it accepts no arguments and is passed none to begin with. The "with (imports)" statement is required to be able to access any other java classes in the bot.
# Plugin API extensions docs
the plugin api includes many functions for ease of programming them without having JDA get in the way of everything.
## sendMessage(string)
This is a much easier way to send messages instead of doing it the weird JDA way. Also handles queueing for you!
##
# External Packages
The plugin API has very bare bones support for nodejs packages. They will most likely work if they dont rely on node too much. Simple place the folders for your plugins into the "node" folder in the plugins folder and you should be able to just use require('name') to load them