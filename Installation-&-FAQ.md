# Installation
There are two ways to use Comicom, either via the ComGUI.exe or via command line.  **You only need to download/install one set, not both**.  That said, the command line version includes `comgui-launcher.py` which will also give you access to the same ComGUI as the exe.    

#### ComGUI.exe
1. Install [ImageMagick (Version 7)](https://imagemagick.org/script/download.php).  It's a simple installation, just click 'next' through and accept all defaults.
1. Download [comgui.exe](https://github.com/bajuwa/ComicCompiler/blob/master/comgui.exe), put it in anywhere you want (but probably not `Downloads` because you might accidentally delete it)   
    a. For ease of use, you can also right-click the exe you've downloaded and select either `Pin to Start`, `Pin to Taskbar`, or `Send to > Desktop (create shortcut)`
1. When you want to compile images, just double click the exe (or click from your start menu, taskbar, or desktop shortcut) and away you go~

#### Command Line
1. Install [ImageMagick (Version 7)](https://imagemagick.org/script/download.php).  It's a simple installation, just click 'next' through and accept all defaults.
1. Install [Python 3.7.x](https://www.python.org/downloads/)
     1. If you have another version of Python 3 available you can try that, but no guarantees all commands/dependencies will be compatible.
1. In a command line terminal, run `pip install comicom`    
1. When you want to compile images just run the following command from your terminal `comicom.py [your args here]`
  
# FAQ
TBD via issue [#65](https://github.com/bajuwa/ComicCompiler/issues/65)
## What is Comicom?
#### What does Comicom even do?
TBD
#### How do I run Comicom?
TBD
#### What are "breakpoints"?
TBD
## Troubleshooting Compiled Pages
#### Page heights are inconsistent   
Try changing the [Breakpoint Detection Mode](#breakpoint-detection-mode) via  `-b 1`
#### Pages are too short  
Increase the [Minimum Height Per Page](#minimum-height-per-page) 
#### My images aren't named `image001.jpg` / Error: "Cannot find any images"  
Change the [Input File Name Prefix](#input-file-name-prefix).  You can also ignore input file prefix via `-i ""` if you know all the files in the directory are supposed to be included.
## Troubleshooting Errors
TBD