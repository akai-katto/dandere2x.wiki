These are the steps I take to make a dandere2x build, start to end.

The guide is a bit bare-bones, favored more towards the programming experienced. PM me on reddit if you need help.



## Requirements

- python, pip, venv 
- cygwin 
- Some dandere2x version

# Introduction

Today I'll be compiling Beta Version 1.6, which may or may not fix some of the bugs associated with log.txt.

# Step 0: Creating The Build Folder

I generally create a seperated build folder dedicated for dandere2x building, to keep it clean.

![](blob:https://imgur.com/b663eb20-27bc-4bde-9887-c348f3ae0432)

Image: A clean folder


# Step 1: Setting up the VENV

I run the following commands (these may change for you) to create the venv.


```
cd C:\Users\windwoz\Desktop\dandere2x_build_folder
python -m venv venv
.\venv\Scripts\activate.bat
```

![](https://i.imgur.com/935nZrd.png)

Image: a venv that's been setup.


# Step 2: Installing pyinstaller and requirements.

I copy the /src/ folder in master into this new folder.

![](https://i.imgur.com/nLSvNHx.png)

Then I install the dandere2x requirements by typing

```
pip install -r .\src\requirements.txt
```

And then installing pyinstaller

```
pip install pyinstaller
```

# Step 3: Creating gui_driver.py

The command I use is

```
pyinstaller -F .\src\gui_driver.py
```

Which will produce gui_driver.exe in .\dist\gui_driver.exe

# Step 4: Compiling dandere2x_cpp.exe

Although any cmake compiler will work, I get dandere2x_cpp.exe straight from the cmake-build-debug folder, when compiled from clion.

![](https://i.imgur.com/j4bzJjE.png)

# Step 5: Drafting the Actual Release

I create a folder called 'release' where I put the actual files needed. I start by going to an older dandere2x release, and copying the 'externals' folder over

![](https://i.imgur.com/x4PvwvN.png)

I then replace the 'dandere2x_cpp.exe' with the file already existing in the 'externals' folder.

![](https://i.imgur.com/gArt1ID.png)

I then copy over the 'yaml file' and the 'workspace' folder, although I generally only include one video in the 'workspace'

![](https://i.imgur.com/BEmmKDr.png)


Our dandere2x release should be good to go now!

(side note, for this release I had to manually create \workspace\log_folder\, since that's what I'm testing to see if it'll fix the log issue for people [ as of 1.6 ] ) 




