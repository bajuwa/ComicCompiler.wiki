## Installation
Regardless of what version you're using (exe or command line) you will need to install [ImageMagick (Version 7)](https://imagemagick.org/script/download.php).  It's a simple installation, just click 'next' through and accept all defaults.

#### ComGUI.exe
1. Download [comgui.exe](https://github.com/bajuwa/ComicCompiler/blob/master/comgui.exe), put it anywhere you want, and double click to open.

#### Command Line
1. Install [Python 3.7.x](https://www.python.org/downloads/)
     1. If you have another version of Python 3 available you can try that, but no guarantees all commands/dependencies will be compatible.
1. In a command line terminal (any is fine), run `pip install comicom`    
  
## FAQ
TBD via issue [#65](https://github.com/bajuwa/ComicCompiler/issues/65)
- Page heights are inconsistent   
       - Try changing the [Breakpoint Mode Detection](#breakpoint-detection-mode) via  `-b 1`
- Pages are too short  
       - Increase the [Minimum Height Per Page](#minimum-height-per-page) 
- My images aren't named `image001.jpg` / Error: "Cannot find any images"  
       - Change the [Input File Name Prefix](#input-file-name-prefix)
       - You can also ignore input file prefix via `-i ""` if you know all the files in the directory are supposed to be included 

## Command Line Arguments
The arguments for **comcom.py** are all optional, and if left unspecified they will use the defaults specified below.  

### Minimum Height Per Page
**Shorthand:** -m [number]  
**Longhand:** --min-height-per-page [number]  
**Default:** 5000  
The minimum allowed pixel height per page.  When combining images, the script will not start looking for a breakpoint until it has first hit this height requirement.

### Input Files
**Shorthand:** -f [file names or regex patterns ...]        
**Longhand:** --input-files [file names or regex patterns ...]        
**Default:** ["image*.jpg"]     
Will only combine files that match the given list of file names or regex patterns.  Regex is resolved via pythons [glob.glob](https://docs.python.org/2/library/glob.html) method     
**Examples:**      
- `comicom.py -f ./image*.jpg` will combine all files in your current directory that start with "image" and have the ".jpg" extension     
- `comicom.py -f ./image000.jpg ./image001.jpg ./image002.jpg` will only combine the three images given, if they exist in the current directory.     
- `comicom.py -f ./part1/*.jpg ./part2/*.jpg ./part3/*.jpg` will only combine all jpg images found in the 3 folders part1, part2, part3.     
- `comicom.py -f ./image00[0-9].jpg ./image011.jpg` will only combine the images numbered 000-009 as well as 011, if they exist in the current directory.     

### Input File Name Prefix 
**Longhand:** --disable-input-sort  
**Default:** False 
If this value is present, then the program will not try to sort the input images and will process them in the exact order they are given/resolved.
**Examples:**      
- `comicom.py -f ./image3.jpg ./image2.jpg ./image1.jpg` will combine the images in 1-2-3 order.    
- `comicom.py -f ./image3.jpg ./image2.jpg ./image1.jpg --disable-input-sort` will combine the images in 3-2-1 order.         

### Input File Name Prefix
**Shorthand:** -i [text]   
**Longhand:** --input-file-prefix [text]  
**Default:** "image"  
**[DEPRECATED] Use the -f parameter instead**
Will only combine images that start with this text.  
**Example:** if a directory contains image001.jpg image002.jpg and test.jpg, and you run `comcom -i image`, only image001.jpg and image002.jpg will be combine in to the final page file.

### File Extension
**Shorthand:** -e [text]   
**Longhand:** --extension [text]   
**Default:** ".jpg"  
The file extension of your output page files. 

### Output Page File Prefix
**Shorthand:** -o [text]   
**Longhand:** --output-file-prefix [text]   
**Default:** "page"  
The text that will go at the start of each output page name. The prefix is followed by a 3 digit number (zero-padded page number) and the **File Extension** that was set that matches the input image file types.

### Output Page Starting Number
**Shorthand:** -osn [number]   
**Longhand:** --output-file-starting-number [number]   
**Default:** 1  
The number of the first output page.

### Output Page Width
**Shorthand:** -ow [number]   
**Longhand:** --output-file-width [number]   
**Default:** [First input images width]  
The explicit width of the output pages. If no value is given, or a value of 0 is given, then the output pages will be the same width as the first input image.
**Note:** This will modify your input images. If you want to avoid losing your original copies then make a backup of them prior to running comcom. 

### Input Directory
**Shorthand:** -id [text]   
**Longhand:** --input-directory [text]   
**Default:** "./"  
**[DEPRECATED] Use the -f parameter instead**
The path to the directory you want to collect image files from. By default it's set to "./" which refers to your **current working directory**, aka the location you're in when you run the script.

### Include Subdirectories
**Shorthand:** -is   
**Longhand:** --include-sub-directories   
**Default:** false  
This will include images in subdirectories.   
**Example:** If there is ./chapter1/image1/image01.jpg and ./chapter1/image2/image02.jpg and you're using the input directory ./chapter1 then, by default, neither image will be found. Enabling this will include both images assuming they match the prefix pattern and file extensions. 

### Output Directory
**Shorthand:** -od [text]   
**Longhand:** --output-directory [text]   
**Default:** "./Compiled/"  
The path to the directory you want to put the new page files in. By default it's set to "./Compiled/" which will create a new folder called 'Compiled' in your **current working directory**, aka the location you're in when you run the script, and put your generated pages in that folder.

### Breakpoint Detection Mode
**Shorthand:** -b [number]   
**Longhand:** --breakpoint-detection-mode [number]   
**Default:** 0  
The "mode" that the script uses to detect where to split up pages. In general, the script will continue to combine images until it  reaches your specified **Minimum Page Height** requirement. After that requirement is hit, it will then start looking for breakpoints. This mode setting controls how the script tries to find these breakpoints.   
**Mode 0:** This is the simplest mode and runs the fastest. It will try to break pages when it adds an image that *ends in a single line of the breakpoint colour*. This means that if your series of images often split panels across images, you will likely generate randomly long page files.  If that's the case, then use mode 1 instead.   
**Mode 1:** This is a more complex algorithm that could take a bit longer as it may need to search the entire image for a breakpoint instead of just the last line of the file.  While this mode takes longer, it often produces more consistent page sizes as it can better handle long unbroken panels or images that don't neatly cut between panels.   

### Breakpoint Row Check Increments
**Shorthand:** -bi [text]   
**Longhand:** --break-points-increment [number]   
**Default:** 10  
When in **Breakpoint Detection Mode #1** this value controls how often the script tests a line in an image file for a breakpoint. Increasing this value will make the script run faster, but may cause smaller gaps to be missed when trying to split.  Reducing the value will do the opposite: script runs slower but will more reliably detect smaller gaps between panels.   
**Example:** When running `comcom -m 1 -bi 10` the script will check row 0 for a breakpoint, then row 10, then row 20, until it either finds a breakpoint or reaches the end of the file.

### Breakpoint Row Check Multiplier
**Shorthand:** -bm [text]   
**Longhand:** --break-points-multiplier [number]   
**Default:** 20  
When in **Breakpoint Detection Mode #1** this value controls how large of a vertical area is pre-tested for a breakpoint before iterating over rows via **Breakpoint Row Check Increments**.   
**Example:** When running `comcom -m 1 -bi 10 -bm 20` this script will first check a vertical strip down the center of the image that's 200 pixels tall (where bi of 10 times bm of 20 equals 200). If this 200 pixel space doesn't contain any breakpoints then the script will skip that area and check the next area of 200 pixels. This value can help reduce the number of horizontal rows tested which will reduce script run time.     
**Note:** When increasing/decreasing the **Check Increments** value, consider decreasing/increasing the **Check Multiplier** such that you stay in a range close to 200-300 pixels, otherwise you may lose performance benefits.

### Split Pages on Colours
**Shorthand:** -c [list of numbers]   
**Longhand:** --split-on-colour [list of numbers]       
**Default:** 0 [pure black] and 65535 [pure white]      
The decimal notation of the colour you want to split on.  Use 65535 for white (which is the default), 0 for black, or any number in that range for your intended colour.    
**Note:** This argument explicitly sets the colours you want to break on, overriding the previous values.    
**Example:** `comcom -c 123` will use the colour 123 instead of 0 and 65535     

### Split Pages on Additional Colours    
**Shorthand:** -C [list of numbers]       
**Longhand:** --additional-split-on-colour [list of numbers]           
**Default:** none      
Adds an additional decimal notation colour you want to split on.     
**Note:** This argument will add a single new colour to the list of colours you want to break on.  You can add as many colours as you want by adding more `+c` arguments.         
**Example:** `comcom -C 123 456 789` will use the colours: 0, 65535, 123, 456, 789        
**Example:** `comcom -c 123 456 789` will use the colours: 123, 456, 789        

### Colour Split Error Tolerance
**Shorthand:** -ce [number]   
**Longhand:** --colour-error-tolerance [number]   
**Default:** 0  
If the images breakpoints aren't always the exact same shade of your specified colour, increasing this value will allow Comcicom to split of colours that are 'close' to the ones you've specified.  Regardless of this error tolerance, the entire horizontal line must still be a solid colour.  When changing this value, take in to account these are error tolerances on the decimal notation of the colour, ie 0 for black and 65355 for white.

### Colour Split Standard Deviation
**Shorthand:** -csd [number]   
**Longhand:** --colour-standard-deviation [number]   
**Default:** 0  
If the images aren't always the exact same colour but are often within a range of colours, change this value to allow for more variance in what decimal colour values are 'accepted' to split by.  The higher this value, the more 'noise' is allowed in the breakpoints. 

### Logging Mode
**Shorthand:** -l [number]   
**Longhand:** --logging-mode [number], --debug, --verbose   
**Default:** 0  
Controls how much text is output to the console while the script is running. Mode 0 only reports the bare minimum of which image range was compiled into which page file.  Mode 1 (aka debug) reports additional info that describes which broad 'decisions' were made during the scripts execution. Mode 2 (aka verbose) will report everything in debug mode as well as specific data values that lead to the script decisions.   
**Example:** `comcom -l 1` is equivalent to `comcom --debug` and `comcom -l 2` is equivalent to `comcom --verbose`

### Confirm Exit
**Shorthand:** -x    
**Default:** unset      
If set, when the program finishes compiling it will prompt you to press enter before terminating itself. This can be useful if you've triggered comcom through other means and don't want the pop up terminal to close immediately after it's done.

### Clean Output Directory 
**Longhand:** --clean    
**Default:** unset      
If set, before the new pages are compiled the program will delete the configured output directory.  This is good if you're reattempting a comcom command and don't want to mix the new pages with the old.

### Open On Complete
**Longhand:** --open    
**Default:** unset      
If set, after the new pages are compiled the program will open the directory it was working in via windows explorer.
