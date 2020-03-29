# ComicCompiler
A small collection of programs that allows you to download and stich webtoons or online comics automatically without cutting through text or speech bubbles. Each program is optional and works independantly of the others, but the most unique and recommended on is [ComCom](#comcom-python-version) which performs the stitching.

## Main Programs
A small demo of the compilation process can be seen here, or you can [view all demos](https://github.com/bajuwa/ComicCompiler/blob/master/demos/):   
![ComCom demo](https://github.com/bajuwa/ComicCompiler/blob/master/demos/simple.gif)

#### ManDL
A javascript program that you add to [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) in order to help load and download the images off of common online chinese comic readers. This program is very minimal as there are other solutions out there that people may already be using.

#### ComCom (Python Version)
A python script that you run via a terminal in order to stitch images together and then split them up in to pages.  When splitting pages the program will do so in a way that does not cut through text or speech bubbles.

#### ComUI
A Graphical UI that can be triggered as an exe program that allows you to access and run [ComCom](#comcom-python-version) without having to use the terminal.
**This is not yet available**

## Legacy Programs
#### ComCom (Shell Version)
A shell script that you run via a bash terminal in order to stitch images together and then split them up in to pages.  When splitting pages the program will do so in a way that does not cut through text or speech bubbles.
**Note:** This version of ComCom is the first one that was made as a 'proof of concept'. Now that it's been proven to be effective, this version of the script will no longer be maintained.  For the most up to date version of the script you should use [ComCom (Python Version)] instead.