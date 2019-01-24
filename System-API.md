
This library is the core of the operating system and allows you to manage it at a basic level. Below are only the most necessary methods due to my laziness to create documentation, however, those that are available will be quite enough for most developers.

## Auxiliary methods

### system.**getTime**(): *float* timestamp

Returns real world Unix timestamp of current system using timezone defined in user properties.

```lua
os.date("%d %b %Y %H:%M:%S" system.getTime())
```

```lua
> 13 Jan 2019 05:10:32
```

### system.**getCurrentScript**(): *string* path

Returns path to currently running script. For example, if you create file named `/MineOS/Scripts/Test.lua` and call this function from it, the following string will be returned:

```lua
> /MineOS/Scripts/Test.lua
```

### system.**parseArguments**(...): *table* arguments, *table* options

Method for programs to parse their arguments. Returns two tables, the first one containing all incoming `arguments`, the second containing `options`. Options must be indicated by a leading `-`, and all options must only be a single character, since multiple characters following a single `-` will be interpreted as multiple options. Options specified with 2 dashes are not split and can have multiple letters. Also, 2-dash options can be given values by using an equal sign. The following example will show how this function works:

```lua
system.parseArguments("meow", "-purr", "--purr", "--meow=purr", "-meow=purr")
```

```lua
> {
    "meow"
  },
  {
    "p"
    "u"
    "r"
    "purrr"
    meow = "purr",
    "m"
    "e"
    "o"
    "w"
    "="
  }
```

## Files-oriented methods

### system.**getTemporaryPath**(): *string* path

Returns path to temporary directory. It's being erased on every MineOS boot.

### system.**createShortcut**(*string* wherePath, *string* forWhatPath)

Creates an shortcut with `.lnk` extension by given `where` path. Shortcut points to a file or directory located on given `forWhat` path.

```lua
system.createShortcut(
	"/MineOS/Users/MyName/Desktop/MyShortcut",
	"/MineOS/Pictures/Dick.pic"
)
```

![](https://i.imgur.com/ODp4lHP.png)

## User methods

### system.**getUser**(): *string* username

Returns currently logged in user name.

```lua
system.getUser()
```

```lua
> Herobrine1488
```

### system.**saveUserSettings**()

Writes currently logged in user settings table to a `%user_path%/Settings.cfg` file.

### system.**getUserSettings**(): *table* settings

Returns currently logged in user settings table. You can change it's keys and values whatever you want and call **system.saveUserSettings**() method.

```lua
local settings = system.getUserSettings()

settings.interfaceWallpaperPath = "/Dick.pic"
settings.localizationLanguage = "Russian"

system.saveUserSettings()
```


### system.**authorize**()

Moves user to authorization interface stage:

![](https://i.imgur.com/6oxhgJc.png)

## Localization methods

### system.**getLocalization**(*string* path): *table* localization

Searches for files with `.lang` extension in directory by given `path` and returns an deserialized `table`.  Priority is given to the language that is set in currently logged in user properties. If required language is not found, this function tries to load `English.lang` file. If it is not found, function tries to load the first available file. If the directory by given `path` is empty, an error occurs.

```lua
system.getLocalization("/Robot.app/Localizations/")
```

```lua
> {
    greeting = "Hello",
    robot = "This is my robot"
  }
```

### system.**getCurrentScriptLocalization**(): *table* localization

Works the same way as **system.getLocalization**() does, but automatically searches for appropriate localization file in `Localizations/` directory located near currently running script:

```
Sample.app/
	Main.lua
	Localizations/
		English.lang
		Russian.lang
```

### system.**getSystemLocalization**(): *table* localization

Returns currently logged in user system localization table.

## How to develop MineOS applications?

Every MineOS application is a directory with  **.app**  extension, which has the following contents:

![2019-01-08 11 03 18](https://user-images.githubusercontent.com/11760002/50817509-0afc1d80-1335-11e9-8618-a187a502d3a4.png)

The **Main.lua**  file is launched on application start, and  **Icon.pic**  is used to display application icon. Application directory is very convenient to store some resources: localization files, images, configs, etc. 

You can click on the corresponding option in the context menu to create sample application:

![2019-01-08 11 31 24](https://user-images.githubusercontent.com/11760002/50818736-fde12d80-1338-11e9-800a-19a2d47719c8.png)

When application directory is created, it's a good time to read [wiki](https://github.com/IgorTimofeev/MineOS/wiki) of how to use system APIs.  You can instantly edit **Main.lua** file to do some source code changes:

![2019-01-08 11 19 32](https://user-images.githubusercontent.com/11760002/50818165-4bf53180-1337-11e9-999a-849b82924f84.png)

![2019-01-08 11 17 46](https://user-images.githubusercontent.com/11760002/50818215-66c7a600-1337-11e9-8a1e-3b37057a48e6.png)

![2019-01-08 11 15 53](https://user-images.githubusercontent.com/11760002/50818028-d12c1680-1336-11e9-9a93-73fe1f1ec566.png)