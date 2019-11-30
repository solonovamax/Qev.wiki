# Command Handler



## How To Use It

* Is my system doing a bunch of stupid things? Probably.
* Should I rewrite it? Probably. I'm just too lazy to do it for a third time, and spend another ~~3 weeks~~ ~~4 weeks~~ ~~5 weeks~~ 6 weeks on it.

Ignoring those points, it's actually ~~pretty simple to use~~ simple for *me* to use.

All commands extend the AbstractCommand class. This class provides 1 method which must be overridden. This is the run method. This method is called every time the command is executed.

### Making a Command

First off, the class for the command needs to be in the `commands` package. This is so that it is found when reflections is running.
In order to properly register the command, you must make a constructor.
This constructor must contain a few things.

#### Setting The Category
To set the category, call `this.setCategory(String categoryName)` in the constructor.
The category needs to be a category that is listed in the category package. How to create new categories will be outlined later.


#### Setting The Description
To set the description, you need to call `this.setDescription(String description)`.


#### Adding Arguments
Adding arguments is a little more complicated.
Arguments are added by using the method `this.setArguments(JSONArray arguments)`.

The JSONArray is an array of arguments. The first item in the list is the first item that the bot will request from the user.

The JSONArray is an array of JSONObjects. Each JSNOObject contains the information for argument. The options are separated into 2 categories. Optional ones and Mandatory ones.

The mandatory ones are `key` and `type`.
* The `key` option is used to set the key under which the argument will be put. This means if you want to get an argument, you need to give it a name. The key is this name.
* Next, the `type` option. The `type` option contains what type of argument you want to use.
The options are `String.class`, `int.class`, `double.class`, `Role.class`, `Member.class`, `TextChannel.class`, `VoiceChannel.class`, `GuildChannel.class`, `boolean.class` and `"BannedUser"`.
What ever type you input here is the type that will be returned when you get the argument.

The optional ones are `optional`, `default`, `error` and `prompt`.
* The `optional` option is either `true` or `false`. This will indicated whether or not the argument is mandatory. This will not return anything when you try to get the argument.
* The `default` option is another way to make it an optional argument. As opposed to the `optional` one, this one will still return something. It will return what ever you attach to this key. Note: this must be the same type as the `type` option.
* The `error` option will be the error that is returned when the user inputs the incorrect thing. This must be a string.
* The `prompt` option is the prompt that will show up to the user when asked to input it.

#### Setting The Usage
To set the usage, simply call `this.setUsage(String usage)`

The syntax for it is pretty simple

Angle brackets (`<>`) enclose optional arguments, curly brackets (`{}`) enclose mandatory arguments.

An example is `ban {user} <reason>`. User is mandatory, reason is not.

#### Setting Client Permissions.

The client permissions are use to know what permissions the bot needs to execute the command.

To set them, use `this.setClientPermissions(Permission... clientPermissions)`.

##### Setting User Permissions

The user permissions are used to know what permissions the user running the command needs to have, in order to run it.

To set them, use `this.setUserPermissions(Permission... userPermissions)`.


### The `run` method

This method is pretty simple. It passes two things. First, the `MessageReceivedEvent` which triggered the command. Note: This event may not contain the whole command. It could only contain the last argument that was inputted. Only use this for sending messages, getting guild objects, etc.

The next argument passed is the `ArgumentContainer`. This contains what ever arguments were outlined in the `this.setArguments(JSONArray arguments)` method. You can get any argument by using one of the get methods, which are `get(String key)`, `getInt(String key)`, `getLong(String key)`, `getDouble(String key)`, `getFloat(String key)`, `getBoolean(String key)`, `getString(String key)`, `getMember(String key)`, `getUser(String key)`, `getRole(String key)`, `getTextChannel(String key)`, `getChannel(String key)`, `getVoiceChannel(String key)` and `getClass(String key)`. I'm pretty sure you can figure out what they return.

They key that you use is what ever you inputted in as the `key` option in the `this.setArguments(JSONArray arguments)` method.

If one of the arguments was set to optional and the user does not set anything, you many receive a NullPointerException. One way to avoid this is by using the `ArgumentContainer.has(String key)` method. This will return a true or false, on whether or not it contains the specified key.

## Description of How I Wrote it.

TODO.