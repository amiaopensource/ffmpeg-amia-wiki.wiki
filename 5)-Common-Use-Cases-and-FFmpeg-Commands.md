**Common Use Cases and FFmpeg Commands**

**Case:**
_I’m an archivist who wants to figure out the properties of an existing AV file…_

**Solution:**
Using ffprobe, a tool which is part of FFmpeg, you can reveal a number of relevant specifications pertaining to the file.

**Command:**_
ffprobe -i {path/inputfile.extension} -show_format -show_streams -show_data -show_versions  

**Result**
Properties (including format, codecs, duration, size, and bitrate) will be listed in the Terminal window.  

**Case:**
_I’m an archivist who wants to generate thumbnails for videos in a collection…_

FFmpeg can try to pick out best one through computer vision -- “makeframes” in dericed github. Not good for closeups!

_I’m an archivist who wants to extract metadata and automatically populate fields in a metadata schema..._

ffprobe -v quiet -pretty -print_format json -show_format -show_streams "{inputfilename}" > "{reportfilename}"

_I’m an archivist who wants to transcode a file to a different format but keep the same audio and video codecs..._

FFmpeg -i {inputfile.extension} -vcodec copy -map 0:a -map 0:v -acodec copy {outputfile.extension}

_I’m an archivist who wants to create a clip from an existing video file without changing any characteristics of the file other than duration..._

FFmpeg -i {inputfile.extension} -ss 00:00:00.00 -t ## -vcodec copy -acodec copy {outputfile.extension}

