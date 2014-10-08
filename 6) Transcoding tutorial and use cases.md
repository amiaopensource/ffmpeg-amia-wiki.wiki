**Transcoding**

Transcoding in ffmpeg allows for a lot of flexibility.  At the most basic level, you can take your input file in any given formats, specify your output audio and video codecs, and get a reformatted file.  That looks like this:

**ffmpeg -i {filepath/inputfile}.{inputwrapper} -vcodec {desired video codec} -acodec {desired audio codec} {outputfile}.{outputwrapper}**

So in a real example, transcoding from a 10-bit uncompressed AVI file to a Quicktime Apple Prores file with AAC audio might look like:  

**ffmpeg -i file.avi -vcodec prores -acodec pcms16le file.mov  **

In this case, we're using 'prores' to specify the prores codec, 'pcms16le' to signify 16-bit PCM audio, and the suffix '.mov' to wrap the video as a Quicktime file.  

(To find out how ffmpeg refers to your desired codec in the libavcodec library, check the [codecs library page](https://github.com/amiaopensource/ffmpeg/wiki/FFmpeg-Codec-Commands).)

However, when all you do is specify a codec, ffmpeg will apply certain defaults based on what it assumes about that codec and what you want in a file.  For example, when h264 is selected, it defaults to a medium profile, and you may want a higher quality video file.  You can get more control over your output by specifying factors such as bit rate, profile, and pixel format.  Typing ffmpeg -h encoder=[codec] will giev you a list of different format-specific options.  

Below are some common use cases for creating those specifications.


***

 

**Use case:** Need to import file into Final Cut Pro that FCP will not support.  
**Example:** FCP will not support the ffv1 codec or mkv container.  
**Solution:** Transcode ffv1 in mkv to uncompressed 4:2:2 video with a Quicktime wrapper, tagged as 2vuy.

**Command:**
 
FFmpeg -i {filepath/inputfile.mkv} -vcodec rawvideo -pix_fmt uyvy422 -vtag 2vuy -acodec copy {filepath/outputfile.mov}
 
**Breakdown:**

ffmpeg: calls the program  
-i: tells ffmpeg that we want to process an input file  
{filepath/inputfile.mkv}: tells ffmpeg what file we want to process  
-vcodec rawvideo: tells ffmpeg that we want to change the video codec of the file  
-pix_fmt uyvy422: specifies that we want to format the pixel as [YUV 4:2:2](http://en.wikipedia.org/wiki/YUV)  
-vtag 2vuy: makes sure that your video will be tagged with the [2vuy codec](http://www.digitalpreservation.gov/formats/fdd/fdd000370.shtml) when programs attempt to extract metadata  
-acodec copy: tells ffmpeg that we don't want to change the audio codec and can copy what's already in the file  
{filepath/outputfile.mov}: renames the file, including the desired codec extension  
(NOTE: Make sure to change the name of the file when transcoding -- otherwise you will accidentally overwrite your file before the transcode is finished.  FFmpeg will warn you about this if it looks like you're going to overwrite an existing file, but it's something to be aware of.)

 

**Use case:** Create full-resolution access file that is compatible with multiple operating systems.
**Example:** Transcode your master/preservation file into H.264 video codec in an MP4 container with 4:2:0 chroma subsampling. Note that this includes the current default preset (medium) for x264 compression quality. For better quality (with slower transcoding), you can substitute one of the following: slow, slower, veryslow. Make sure you have the x264 library installed. Instructions are here: http://www.FFmpeg.org/general.html#x264 Also note that you have to include the pixel format command -pix_fmt yuv420p so that the video can be played in Quicktime.

FFmpeg -i {filepath/inputfile.extension} -vcodec libx264 -pix_fmt yuv420p -preset medium -crf 18 {filepath/outputfile.extension}
