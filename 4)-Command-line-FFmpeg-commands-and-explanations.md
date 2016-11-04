**FFmpeg Commands**

**Baseline syntax of an FFmpeg command...**

`ffmpeg [global_options] {[input_file_options] -i ‘input_file’} ... {[output_file_options] ‘output_file’} ... `

**Breakdown of commands:**

Here is an example of a command (used below) that transcodes ffv1 in mkv to an uncompressed file in mov.
ffmpeg -i {filepath/inputfile.mkv} -vcodec rawvideo -pix_fmt uyvy422 -vtag 2vuy -acodec copy {filepath/outputfile.mov}

`ffmpeg`  
* A command must always start with ffmpeg because we are calling the program.

`-i {filepath/inputfile.mkv} ` 
* `-i` is the command for input. Type `-i` and follow it with the file you want to work with (without the curly brackets).

`-vcodec rawvideo`  
* `-vcodec` is the command for setting the video codec. In this example, we are looking to work with raw video and no codec, hence "raw video." 

`-pix_fmt uyvy422`  
* `-pix_fmt` sets the pixel format. uyvy422 represents the desired format. It also defines color space, chroma subsampling, endianness, channel order (packed or palleted - rgb, brg, bbb, etc), bit depth. You must research and know the codec source pixel format and codec target pixel format are compatible.

`-vtag 2vuy` 
* `-vtag` forces a video tag or fourcc onto the file. FOURCC is an identifier for a video codec, compression format, color, or pixel format. 2vuy is the codec.

`-acodec copy`  
* `-acodec` forces the audio codec onto the file. The copy after the command copies the stream.

`{filepath/outputfile.mov} ` 
* This is where you want to export your new, transcoded file (without the curly brackets). 

**Definitions of commonly used FFmpeg options:**

* `-acodec` sets the audio codec and is followed by the desired audio codec.
* `-i` means input. It is followed by the full file name.
* `-b` sets the video bitrate and is followed by the desired bitrate.
* `-pix_fmt` sets the pixel format and is followed by the desired format. (see above in breakdown for more information)
* `-r` sets the video frame rate and is followed by the desired frame rate.
* `-vcodec` sets the video codec and is followed by the desired video codec. 
