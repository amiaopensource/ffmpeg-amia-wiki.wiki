**Commonly-used audio and video encoders**

**Video:**  
DV: dvvideo  
MPEG-2: mpeg2video, mpegvideo  
h264: libx264  
Uncompressed 4:2:2 10-bit: v210  
Apple Prores: prores 
JPEG 2000: jpeg2000, libopenjpeg

**Audio:**  
24-bit PCM:  pcm_s24be, pcm_s24le  
AAC: AAC  


**You can generate the list of codecs, corresponding to the actual installed version of FFmpeg, with the command:**

`ffmpeg -codecs -loglevel quiet`
