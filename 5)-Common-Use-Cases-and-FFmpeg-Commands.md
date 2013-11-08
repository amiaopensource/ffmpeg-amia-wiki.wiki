**Common Use Cases and FFmpeg Commands**

_I’m an archivist who wants to put some video on the web._
I should first figure out what my requirements are: 
Desired format/wrapper, desired video codec, desired audio codec, desired bitrate (under 1mbit), multipass option enabled, progressive, pixel format (incorporates color space, chroma subsampling, endianness, channel order (packed or palleted - rgb, ggg, bbb), bit depth - only 8 bit depth should be used for web video). Must correspond to target format - 4:2:0 that works with the color space in the original and the derivative.
[Needs more info...]

Or, ask your web developer to contribute specifications for the desired file format and evaluate results on sample files.

_I’m an archivist who wants to generate thumbnails for videos in a collection…_
FFmpeg can try to pick out best one through computer vision -- “makeframes” in dericed github. Not good for closeups!

_I’m an archivist who wants to figure out the properties of an existing AV file…_

Use ffprobe, a tool which is part of FFmpeg. To list everything that ffprobe can tell you about the file, use ffprobe -i {path/inputfile.extension} -show_format -show_streams -show_data -show_versions and the properties will be listed in the Terminal window. -show_format will deliver metadata about the container and -show_streams about the video stream or streams. 

_I’m an archivist who wants to extract metadata and automatically populate fields in a metadata schema..._

ffprobe -v quiet -pretty -print_format json -show_format -show_streams "{inputfilename}" > "{reportfilename}"

_I’m an archivist who wants to transcode a file to a different format but keep the same audio and video codecs..._

FFmpeg -i {inputfile.extension} -vcodec copy -map 0:a -map 0:v -acodec copy {outputfile.extension}

_I’m an archivist who wants to create a clip from an existing video file without changing any characteristics of the file other than duration..._

FFmpeg -i {inputfile.extension} -ss 00:00:00.00 -t ## -vcodec copy -acodec copy {outputfile.extension}

