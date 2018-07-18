**Transcoding**

Transcoding in ffmpeg allows for a lot of flexibility.  At the most basic level, you can take your input file in any given formats, specify your output audio and video codecs, and get a reformatted file.  That looks like this:

`ffmpeg -i {filepath/inputfile}.{inputwrapper} -vcodec {desired video codec} -acodec {desired audio codec} {outputfile}.{outputwrapper}`

So in a real example, transcoding from a 10-bit uncompressed AVI file to a Quicktime Apple Prores file with AAC audio might look like:  

`ffmpeg -i file.avi -vcodec prores -acodec pcm_s16le file.mov`

In this case, we're using 'prores' to specify the prores codec, 'pcm_s16le' to signify 16-bit PCM audio, and the suffix '.mov' to wrap the video as a Quicktime file.  

(To find out how ffmpeg refers to your desired codec in the libavcodec library, check the [codecs library page](https://github.com/amiaopensource/ffmpeg/wiki/FFmpeg-Codec-Commands).)

However, when all you do is specify a codec, ffmpeg will apply certain defaults based on what it assumes about that codec and what you want in a file.  For example, when h264 is selected, it defaults to a medium profile, and you may want a higher quality video file.  By default, ffmpeg also only transcodes one video stream and one audio stream for each file; if there are multiple streams, they will not be included in the final output.  You can get more control over your output by specifying factors such as bit rate, profile, pixel format, and number of streams transcoded.  Typing ffmpeg -h encoder=[codec] will give you a list of codec-specific options that you can use to customize the different codecs.  

Below are some common use cases for creating those specifications.


***

 

**Use case:** Need to import ffv1 file into Final Cut Pro, but FCP will not support the ffv1 or mkv container.  
**Example:** Transcode ffv1 in mkv to uncompressed 4:2:2 video with a Quicktime wrapper, tagged as 2vuy.

**Command:**
 
`ffmpeg -i {filepath/inputfile.mkv} -vcodec rawvideo -pix_fmt uyvy422 -vtag 2vuy -acodec copy {filepath/outputfile.mov}`
 
**Breakdown:**

`ffmpeg`: calls the program  
`-i`: tells ffmpeg that we want to process an input file  
`{filepath/inputfile.mkv}`: tells ffmpeg what file we want to process  
`-vcodec rawvideo`: tells ffmpeg that we want to change the video codec of the file  
`-pix_fmt uyvy422`: specifies that we want to format the pixel as [YUV 4:2:2](http://en.wikipedia.org/wiki/YUV)  
`-vtag 2vuy`: makes sure that your video will be tagged with the [2vuy codec](http://www.digitalpreservation.gov/formats/fdd/fdd000370.shtml) when programs attempt to extract metadata  
`-acodec copy`: tells ffmpeg that we don't want to change the audio codec and can copy what's already in the file  
`{filepath/outputfile.mov}`: renames the file, including the desired codec extension  
(NOTE: Make sure to change the name of the file when transcoding -- otherwise you will accidentally overwrite your file before the transcode is finished.  FFmpeg will warn you about this if it looks like you're going to overwrite an existing file, but it's something to be aware of.)


***

**Use case:** I need to put my file in a different codec, but I don't want to change anything about the actual video or audio content.  
**Example:** Copy the audio and video streams, but change the codec in the output file.

**Command:**

`ffmpeg -i {inputfile.avi} -vcodec copy -map 0:a -map 0:v -acodec copy {outputfile.mov}`

**Breakdown:**

`ffmpeg`: calls the program  
`-i`: tells ffmpeg that we want to process an input file  
`{filepath/inputfile.avi}`: tells ffmpeg that we want to process an avi file
`-vcodec copy`: tells ffmpeg that we don't want to change the video codec and can copy what's already in the file  
`-map 0:a` : tells ffmpeg that we want to include all audio streams  
`-map 0:v` : tells ffmpeg that we want to include all video streams  
`-acodec copy`: tells ffmpeg that we don't want to change the audio codec and can copy what's already in the file  
`{filepath/outputfile.mov}`: renames the file, including the desired codec extension  



***


**Use case:** Create full-resolution access file that is compatible with multiple operating systems.  
**Example:** Transcode your master/preservation file into H.264 video codec in an MP4 container 

(NOTE: In order to transcode to x64 video, you will need to make sure you have the x264 library installed. Instructions are here: http://www.FFmpeg.org/general.html#x264.)

**Command:**

`ffmpeg -i {filepath/inputfile.extension} -vcodec libx264 -acodec copy {filepath/outputfile.mp4}`

**Breakdown:**

`ffmpeg`: calls the program  
`-i`: tells ffmpeg that we want to process an input file  
`{filepath/inputfile.extension}`: tells ffmpeg what file we want to process  
`-vcodec libx264`: tells ffmpeg that we want to change the video codec of the file to h264
`-acodec copy`: tells ffmpeg not to change the audio codec  
`{filepath/outputfile.mp4}`: renames the file, including the desired codec extension  


**Modification:** libx264 defaults to a 'medium' preset for compression quality and a crf of 23.  For better quality with slower transcoding, the following can be substituted: slow, slower, veryslow; the CRF (constant rate factor, the default quality settings for x264 compression) can also be altered to indicate less compression. 

**Command:**

`ffmpeg -i {filepath/inputfile.extension} -vcodec libx264 -acodec copy -preset veryslow -crf 18 {filepath/outputfile.mp4}`

**Breakdown:**  

`-preset veryslow`: indicates that you're willing to wait longer for the highest quality file
`-crf 18`: specifies a lower Constant Rate Factor for less compression 

**Modification:** libx264 also defaults to a 4:2:2 pixel format.  Some versions of Quicktime can't read x264 files in 4:2:2.  In order to allow the video to play in all Quicktime players, it is necessary to specify a pixel format of 4:2:0.  

**Command:**

`ffmpeg -i {filepath/inputfile.extension} -vcodec libx264 -pix_fmt yuv420p -acodec copy -preset medium -crf 18 {filepath/outputfile.mp4}`

**Breakdown:**

`-pix_fmt yuv420p`: specifies a pixel format of YUV 4:2:0 to allow the file to play in a standard Quicktime player


***

