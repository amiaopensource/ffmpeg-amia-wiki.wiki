**CAVEAT many links on this page are broken (2016-05-06).**

**Installation**
You might need help installing and configuring depending on your specific context and applications. We are including here general instructions followed by use cases for specific applications specific to archivist’s applications, sampled from our group.

**Mac installation:**
http://FFmpeg.org/trac/FFmpeg/wiki/MacOSXCompilationGuide  
Make sure Xcode is installed on your computer. Versions of this vary depending on your operating system version. See App Store for most recent version, and https://developer.apple.com/ for previous versions. 
Choose a package manager. Our example here will use Homebrew.  
Install Homebrew (see http://brew.sh/ for most updated information and installation instructions). Advantages to using a package manager like this to install include easily installed updates - just type brew update FFmpeg
Open terminal and copy/paste, then press enter:   
ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"  
Make sure you know what you want to do with FFmpeg! There are several tools available as part of the project and some aspects of installation that are optional depending on need. See the FFmpeg site if you have questions. 
External libraries can be found here:   
	http://www.FFmpeg.org/general.html#External-libraries  
Make sure that if you care about having the most current version of FFmpeg, include the --HEAD flag.   

Useful tips:   
You can use the -codecs and -formats flags to list supported codecs and formats (also known as wrappers or containers).   
The wiki includes a lot of information that might be useful to your particular application: http://FFmpeg.org/
Installation instructions from AMIA FFmpeg workshop 2012 - http://tny.cz/42a5f44a  
http://FFmpeginstaller.com/index.php  

**Installing FFMpeg,  FFProbe, and FFPlay on Windows**  
 
As FFmpeg is open source software, it can be downloaded in a ready-to-use form for end-users as well as in a source code form for programmers who are interested in modifying and improving the software.  These instructions will focus on end-users who will install the software in the ready-to-use form.  This form is referred to on the file download site as a “Static Build”.  
 
Since FFmpeg can be modified by programmers who have special needs and who adapt the software to meet those needs, FFmpeg is available in not only a “standard” version, but also in several special-purpose versions.  Unless you are seeking something special, the standard version is your best choice.  
 
The most recent version of FFmpeg for Windows can be downloaded from http://FFmpeg.zeranoe.com/builds/, you need only select a 32 bit version or a 64 bit version depending on the type of PC system it will be installed on.  When you download the FFmpeg file, choose to save the file at any convenient location such as the desktop.  
 
The files available for download from this source are Zip files and cannot be used directly, but must have their contents extracted.  Another program, 7-Zip must be installed to perform this task and can be downloaded from here: 7-Zip.  Again, choose to save the file to the desktop.  
 
Before beginning the installation of either 7-Zip or FFmpeg, it is a good idea to create a Windows System Restore point.  You can find the built-in utility for this purpose using Windows Help.  When creating a restore point, you will be asked to name it something like “Before FFmpeg”.  
 
To install 7-Zip, simply double click the file you downloaded.  It will install quickly and will appear with your other programs in the start menu as “7-Zip File Manager”.  Run this program and use its interface to navigate to the FFmpeg file downloaded to the desktop.  Once you select the downloaded file, a folder with the same name will appear in the 7-Zip window.  Select this folder then click Extract.  A copy of this folder will be saved at the location you select, again the desktop is a good choice.  
 
FFmpeg does not install itself as a regular windows program since it is not used like a regular Windows program.  You will need to copy the program files to an appropriate folder and tell Windows where to find them.  Start by opening “My Computer” using the desktop icon or through the start menu and navigate to your system drive.  Open the “Program Files” folder (or “Program Files (x86)” on a 64 bit system).  Create a new folder named “FFMPEG”, and open that folder. Leaving that open, also open the downloaded folder with the long name that you extracted earlier.  Open the folder named “bin” found within.  The three FFmpeg executable files are located here.  Copy those three files into the FFMPEG folder you have open.  
 
Finally, tell Windows where to find those files.  Right click on My Computer and select “Properties”.  Click on the “Advanced” tab then click the “Environment Variables” button.  Scroll through the “System Variables” and select “Path”.  Click the edit button, then move the cursor to the end of the “Variable Value” box.  Type a semicolon then type or paste the full path of the FFMPEG folder.  This will look something like “C:\Program Files\FFMPEG\” (or “C:\Program Files (x86)\FFMPEG\” on a 64 bit system).  Click OK several times to close all of the System Properties windows.  You can also close all of the folder windows.  
 
FFmpeg is a command-line program.  To use FFmpeg you must open a Command Prompt window found in the Start Menu or by using Windows Help.  To test your installation of FFmpeg, enter the following command into the Command Prompt window: “FFmpeg –version” and press Enter (don’t type the quotes).  You should get a response that will list the FFmpeg version followed by a bunch of information.  If you typed the command correctly, yet did not get a response, double check your entry for the Path value by typing “path” <Enter> into the command prompt window and confirm that the path to your FFMPEG folder appears correctly.  If not, repeat the steps to edit the path and enter it correctly.

**Linux installation using linuxbrew**

First install linuxbrew, a package manger originally designed for OS X, which has been ported to Linux. You can install linuxbrew by pasting the following command at a Terminal prompt:

ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/linuxbrew/go/install)"

Then add to your .bashrc or .zshrc the following lines:

export PATH="$HOME/.linuxbrew/bin:$PATH"  
export MANPATH="$HOME/.linuxbrew/share/man:$MANPATH"  
export INFOPATH="$HOME/.linuxbrew/share/info:$INFOPATH"  

After successful installation you should execute:

brew doctor

Once linuxbrew is installed, you can build FFmpeg e.g. with the command:

brew install ffmpeg --with-freetype --with-openjpeg --with-x265
