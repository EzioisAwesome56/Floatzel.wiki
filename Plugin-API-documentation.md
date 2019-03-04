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