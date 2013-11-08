Troubleshooting  

_My input file or destination path cannot be found or does not exist_  
Ensure the filepaths are correct. Depending on your operating system, the filepath may need to be formulated in a particular way.
If you are writing to an external drive, ensure that it is formatted so that you can write to it with your operating system, and also that it has not been write protected by hardware or software.
If your filename contains spaces, you will need to enclose it in double quotes.

_My commands don’t do anything._  
Did you cut and paste the command from an MS Word document or other software that could introduce extra codes into the command, or change your hyphens to em-dashes? Copy the command from a plain-text program.

_I made a file but I can’t play it at all._  
Are you playing it back in a program that is capable of playing those audio and video codecs? FFplay will play back anything FFmpeg creates, but other programs may not. To play using ffplay: ffplay {path/filename}

_I made a file but it stutters when I play it. I must have done something awful._  
Did you use a lossless codec, or even uncompressed data? You may have created a file that’s too large for your system or software to play back comfortably. Try it on a more powerful system or better software.

_I just want to make a standard dv file but I don’t know all the dv specifications._  
Ffmpeg knows them. Include -target dv in the command just before the output path & filename. You can further specify ntsc or pal: -target ntsc-dv or -target pal-dv

_How do I know which types of files my version of FFmpeg can work with?_  
Enter FFmpeg -formats to get a list of the formats your version can handle.
