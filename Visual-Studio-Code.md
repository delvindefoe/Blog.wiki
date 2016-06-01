Visual Studion Code, or VS Code, as it is often called, is a relatively new lightweight editor that provides tooling support for HTML, CSS, Javascript, TypeScript, Python, and many more programming languages. Some of these languages are supported by default, and others, via plugin (or extension) installation.

## Install Visual Studio Code

### Download Visual Studio Code

VS Code can be installed easily on Windows, Mac OS X, or LINUX by downloading the appropriate binaries from the [VS Code download page](http://code.visualstudio.com/Download). 

### Setup Visual Studio Code

After downloading the binaries, follow the [Setting up Visual Studio Code](http://code.visualstudio.com/docs/editor/setup) instructions posted on the VS Code website.

As part of the setup instruction, it is important that you configure your installation to allow you to run the command ```code .``` in a terminal or at the command prompt.  Instructions for doing so are also available as part of the [Setting up Visual Studio Code](http://code.visualstudio.com/docs/editor/setup) instructions. Here's a quick overview of those instructions:

1.    Launch VS Code.
2.    Open the VS Code **Command Palette** by typing the fallowing key combinations from your keyboard.

        a. Command + Shift + P (if you are using a Mac)
        b. Control + Shift + P (on Windows or LINUX)

3.    Type `shell command` in the **Command Palette** to find the **Shell Command: Install 'code' command in PATH** command. You should see something that looks like this. ![setup vs code launcher](http://code.visualstudio.com/images/setup_shell-command.png)
4.    Execute that command, then restart your terminal or command prompt (or you can open up new ones).
5.    From the terminal or command prompt, navigate to a folder of your choice and enter the command `code .`, then press ENTER to fire-up VS Code from that folder and begin editing files in that location.  