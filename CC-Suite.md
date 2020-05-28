CC Suite is a CLI python program that will help manage your unstitched comic images and perform compilation related actions on them in bulk.  This program is part of the comicom package you install via the [Comicom CLI Installation Instructions](https://github.com/bajuwa/ComicCompiler/wiki/Installation#command-line).  The basic breakdown consists of 4 parts: [downloading], [ad removal], [waifu2x], and [compilation].  All parts except compilation are optional, and whether or not they are performed (as well as *how* they are performed) is dependant on your [Config File](#config-file).
Once you've got your config file set up you'll be able to run a command like `cc-suite.py Naruto 1-20` to get 20 chapters of waifu'd, ad-free Naruto without any extra work~

## Config File
CC Suite's config file is probably the most important part of the whole process.  This is where you'll configure where your image files will be kept, where you will download your chapters from, what ad images you want to remove, whether you will run your image through waifu, and, of course, how you want to compile your chapters.

To get started, type `cc-suite.py --config` into your command line terminal. This will automatically open up your config file using your default text editor.  If the file does not open, check your command terminal for a printout of the path of the file and you can open it up manually instead.  If the config file doesn't exist a new one with default settings will be created for you.

In the config file, you should see something like this (don't worry if it looks long/intimidating, we'll cover all these options in later sections as we need them):
```
# Use this config file to control how you will download/compile comic series
# The [default] settings structure will apply to all series.
# You can add new [series] settings that override some (or all) of the defaults if you need them

[default]
# This is the full folder path of your system that you want all of CC-Suite 
working_directory=C:/CCSuite/
# Folder that will be created to store input/output images; If blank, will use the [shortkey]
folder_name=
# The url that you want to download your source images from (if download fails, program will stop)
# for supported sources, see: https://manga-py.com/manga-py/#resources-list
# Note: The 'chapter number' you provide to mangapy should match the index of the chapter list on the site you're downloading from
# Example: If the series has a 'preview', then that will be at index 1 and the actual 'chapter 1' will be at index 2
mangapy_source=
# The local path where you expect your input images to be (will ignore if you've included a mangapy_source)
local_input=C:/Users/YOUR_NAME/Downloads/*.jpg
# The local path where you've stored any ad files that you would like automatically removed from input images
ads_folder=
# The DeepAI API key required to use the online Waifu2x site (will waifu at 2x magnification and level 2 denoise)
# If no key is provided, the input images will not be waifu'd and the program will continue with compilation
# You will need to create an account and check your dashboard for your api key: https://deepai.org/dashboard/profile
waifu_key=
# Any additional arguments you want comicom.py to use (no need to set input/output values)
arguments=--info --open -m 1:10 -M 1:3 -bb 50%

# Example config format.... 
# Any arguments input here will override those found in [default]
[tst] 
folder_name=Testing
arguments=--debug
```
Anything starting with a `#` is just a comment that helps you understand the configuration that comes below it.  As far as the program is concerned, these are the important parts:
```
[default]
working_directory=C:/CCSuite/
folder_name=
mangapy_source=
local_input=C:/Users/YOUR_NAME/Downloads/*.jpg
ads_folder=
waifu_key=
arguments=--info --open -m 1:10 -M 1:3 -bb 50%

[tst] 
folder_name=Testing
arguments=--debug
```
The config file comes with two parts: a 'default' set of configurations that will apply to all series you work with, and then any number of sections dedicated to specific series configurations (in this case we use 'tst' as an example).  While the config file details these configurations in greater detail, the main thing to take away is that each 'series' will first use the default configurations *unless* you have overridden them in another configuration. So in the above example, if you ran `cc-suite.py tst 1` then you would be processing chapter 1 from series configuration 'tst', and the final configurations it would use would be:
```
working_directory=C:/CCSuite/
folder_name=Testing
mangapy_source=
local_input=C:/Users/YOUR_NAME/Downloads/*.jpg
ads_folder=
waifu_key=
arguments=--debug
```
You can add as many sections like 'tst' as you want, and you can also run commands like `cc-suite.py other-test 1` without having explicitly set up a section called `other-test` (it will just use all the default settings). 