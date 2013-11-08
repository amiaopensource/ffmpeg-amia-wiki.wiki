**Transcoding**

Use case: Need to import file into Final Cut Pro that FCP will not support. 
Example: FCP will not support the ffv1 codec or mkv container.
Solution: Transcode ffv1 in mkv to uncompressed in mov.
 
FFmpeg -i {filepath/inputfile.mkv} -vcodec rawvideo -pix_fmt uyvy422 -vtag 2vuy -acodec copy {filepath/outputfile.mov}
 
	- for online use/access

Use case: Create full-resolution access file that is compatible with multiple operating systems.
Example: Transcode your master/preservation file into H.264 video codec in an MP4 container with 4:2:0 chroma subsampling. Note that this includes the current default preset (medium) for x264 compression quality. For better quality (with slower transcoding), you can substitute one of the following: slow, slower, veryslow. Make sure you have the x264 library installed. Instructions are here: http://www.FFmpeg.org/general.html#x264 Also note that you have to include the pixel format command -pix_fmt yuv420p so that the video can be played in Quicktime.

FFmpeg -i {filepath/inputfile.extension} -vcodec libx264 -pix_fmt yuv420p -preset medium -crf 18 {filepath/outputfile.extension}
