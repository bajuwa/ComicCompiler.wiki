CC Suite is a CLI python program that will help manage your unstitched comic images and perform compilation related actions on them in bulk.  This program is part of the comicom package you install via the [Comicom CLI Installation Instructions](https://github.com/bajuwa/ComicCompiler/wiki/Installation#command-line).  The basic breakdown consists of 4 parts: [downloading](#downloading), [ad removal](#ad-removal), [waifu2x](#waifu2x), and [compilation](#compilation).  All parts except compilation are optional, and whether or not they are performed (as well as *how* they are performed) is dependant on your [Config File](#config-file).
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

## Downloading
### Manga-py
Right now only a simple downloader called [manga-py](https://github.com/manga-py/manga-py) is supported directly within CC Suite, but if you already have a downloader you like then download separately and continue to use CC Suite using [local files only](#local-files).
If you choose to use manga-py then  you need to follow two steps:
1. Run the command `pip install manga-py`
1. Update the `mangapy_source` in your series configuration (not your default) with the url link to the **main chapter list of the series** (not the individual chapter). For example, if you wanted to get the series Evil King's Wicked Consort in chinese from ac.qq, you would use:
`mangapy_source=https://ac.qq.com/Comic/comicInfo/id/642694`

**Warnings:** 
1. Downloaders like manga-py do not download based off of the chapter numbers you are familiar with. They use the index listings of chapters to determine the chapter number. For example if the series list has: "Prologue, Chapter 1, Chapter 2" then asking for `cc-suite.py EvilKing 1` will actually get you the *first* chapter which is the prologue
1. Manga-py is finicky as shit. Sometimes it will just decide to not download your chapter(s) and you'll have to try again later. It will eventually work, but honestly if it doesn't work the first time then it will probably be faster to download some other way.

### Local Files
If you've already got the images you want to use then you've got two options:
1. Always put the files for a single chapter in one directory (perhaps you've extracted a zip file directly to your downloads folder) and then put that directory in the `local_input` configuration. This configuration uses wildcards to identify the individual files to use, so don't forget to add something like `*.jpg*` to capture just the jpg files or `*.*` to capture all files in that directory.
`local_input=C:/Users/bajuwa/Downloads/*.jpg`
2. Put the files directly in to your CC Suite folders while following this pattern: `working_directory -> folder_name -> ch###`.  From our previous config file example, that would look something like this: `C:/CCSuite/Testing/ch001/`
      1. When you run the command `cc-suite.py tst 1` the program will first look at this location for the images. If it finds them then it will automatically skip downloading or finding other local images and skip to the next step.
      1. When you use the first method via `local_input` then CC Suite will automatically move those files to this location.

## Ad Removal
CC Suite performs a very basic form of ad removal. You take images of ads you don't want included in your chapters and place them in a specific directory. Then you add that directory to your config file under `ads_folder`.  For ads that occur in multiple series/sources you can set your default config to something like `ads_folder=C:/CCSuite/ads/` or you can add series specific configurations like `ads_folder=C:/CCSuite/Testing/ads`.  When CC Suite runs it will compare the first and last few images to see if they match any files included in your `ads_folder` and automatically delete them from your input image list.

## Waifu2x
[Waifu2x](https://en.wikipedia.org/wiki/Waifu2x) is a popular image denoising program that works well on cartoon style images.  Applying 'waifu2x' to your images will help combat the jpg noise that will likely be present in images your get online.  
CC Suite uses an online API to waifu your images, which means you don't have to download or install waifu yourself (but also means you need internet).  The API is also somewhat limited and will only run using 2x magnification (up to a max width of 1600px) and level 2 denoising.  Lastly, while this API is initially free for your first 10,000 images, **you will have to pay 50 cents per 1000 input images after your free trial is over**. This is an option for people who are otherwise limited in their ability to install other local waifu installations, but should not be relied on for long term use.
To have CC Suite apply Waifu2x to your images you need to:
1. Create a free account at [DeepAi](https://deepai.org/) (simply logging in via Google, Twitter, Github, or LinkedIn works too and is easier)
1. Go to your [dashboard](https://deepai.org/dashboard/profile) and copy the API key that appears near the top of your dashboard.
      1. Your api key will look something like this `e9d1ddc2-399b-491d-a30e-f98994d5b397` (but don't use that one, it's just a demo id)
1. In your config file, paste your api key into your `waifu_key` configuration.  Remember that if you put this in your default configurations you will trigger waifu for all series, but if you only want certain series to be waifu'd then you should put your waifu key under that specific series configuration instead.
1. If you don't want you images to be too large (since waifu will try to double their size) then you should add the [Output Page Width](https://github.com/bajuwa/ComicCompiler/wiki/Tutorial:-Input-Arguments#output-page-width) argument to your `arguments` configuration to reduce the final page size down to something you're more comfortable working with.

## Compilation
Last step!  This part basically just takes your `arguments` configuration and uses it to run [Comicom](https://github.com/bajuwa/ComicCompiler/wiki) so make sure you're familiar with [Comicom CLI arguments](https://github.com/bajuwa/ComicCompiler/wiki/Tutorial:-Input-Arguments).  
Your default configuration already comes prepopulated with some values, but if you don't like those you can always remove them or change them to your own.