
## Getting started with ducky scripts
### Syntax
Ducky script is an easy language with very intuitive instructions that you can find below.

Every instruction must be on a new line.

Every command is written in ALL CAPS.

### Comments
To comment your code you can use the ```REM``` instruction. If you're already familiar with programming languages, this is the equivalent to ```//```.

| Commands      | Description              |
| ------------- | -------------------------|
| REM           | The line will be ignored |

Example :
```
REM This is a comment explaining what the following section is about and will not be interpreted as a command.
```

### Delays
In most cases you will have to use delays in your script simply because your computer cannot process everything instantly (some windows may take a few seconds to open, etc.)

| Commands      | Description                                      | Parameter                                                |
| ------------- | ------------------------------------------------ | -------------------------------------------------------- |
| DEFAULTDELAY  | Set the time to wait between each of the commands| A delay value (in milliseconds * 10) between 1 and 10000 |
| DEFAULT_DELAY | Same as above                                    | A delay value (in milliseconds * 10) between 1 and 10000 |
| DELAY         | Set the time to wait between two commands        | A delay value (in milliseconds * 10) between 1 and 10000 |

```DEFAULT_DELAY``` is an optional command to specify the delay between each command in the script. This is very useful for debugging. ```DEFAULT_DELAY``` **have to be placed at the beginning of the script**.

Example 0 : Make the script wait 1,5 seconds after each instruction.
```
DEFAULT_DELAY 1500
```

Example 1 : Make the script wait for 1,5 seconds after INSTRUCTION1 and INSTRUCTION2.
```
INSTRUCTION1
DELAY 1500
INSTRUCTION2
```

### Keystroke
Ducky-encoder can take multiple keyboard layouts so be careful when encoding your payloads. Both [Ducky Encoder](https://shop.hak5.org/pages/ducky-encoder) and [Ducktoolkit](https://ducktoolkit.com/) can be useful to help you.

| Commands      | Comment                 |
| ------------- | ----------------------- |
| WINDOWS       |                         |
| GUI           | Same as the Windows key |
| MENU          |                         |
| APP           | Same as the MENU key    |
| SHIT          |                         |
| ALT           |                         |
| CONTROL       |                         |
| CTRL          | Same as the CONTROL key |
| SPACE         |                         |
| HOME          |                         |
| END           |                         |
| PAGEUP        |                         |
| PAGEDOWN      |                         |
| INSERT        |                         |
| DELETE        |                         |
| UPARROW       |                         |
| DOWNARROW     |                         |
| DOWNARROW     |                         |
| LEFTARROW     |                         |
| RIGHTARROW    |                         |
| TAB           |                         |
| ESCAPE        |                         |
| ESC           | Same as the ESCAPE key  |
| CAPSLOCK      |                         |
| NUMLOCK       |                         |
| SCROLLOCK     |                         |
| PRINTSCREEN   |                         |
| PAUSE         |                         |
| BREAK         | Same as the PAUSE key   |
| F1-F12        | From F1 to F12          |
| a-zA-Z        | All letters             |

### Write text
You can easily emulate the input of a whole string with the ```STRING``` command.
| Commands      | Description                             |
| ------------- | --------------------------------------- |
| STRING        | The following text will be typed        |

Example:
```
STRING I want that exact text to be written
```

### Examples
```
REM This is an example script for the rubber ducky
DELAY 1000
REM Open Windows cmd as administrator
GUI r
DELAY 500
STRING powershell Start-Process cmd -Verb runAs
ENTER
DELAY 1500
ALT o
REM Now you can do whatever you want with the command prompt and admin rights
```


You can find the official Hak5 documentation [here](https://docs.hak5.org/hc/en-us/articles/360010555153-Ducky-Script-the-USB-Rubber-Ducky-language).