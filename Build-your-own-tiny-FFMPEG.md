# Introduction
FFMPEG is known to be a swiss knife for all things video related. Decoding, encoding, demuxing, remuxing, resizing, and anything else you can think of regarding video - FFMPEG does it! That said, there are times when you want FFMPEG to do something really simple instead of doing everything. This is the guide that will help you out with that goal!

# Definition
For this tutorial, our goal is to achieve the following:

 * FFMPEG should be optimized for final binary size, not speed.
 * FFMPEG should only be able to decode H.264 video.
 * FFMPEG should only be able to encode H.264 video. Optionally, it can just copy the incoming video codec to the destination file.
 * FFMPEG should be able to just copy the incoming audio codec to the destination file.
 * FFMPEG should be able to resize the incoming video.
 * FFMPEG should be able to demux and (re)mux MP4 files. (MP4s are containers that can hold audio and video, in this case H.264 video and arbitrary audio.)

Our target command will look like this:

    # Resize "The Simpsons Movie - Trailer.mp4" to half its original width and height,
    # then re-encode the result to H.264, copy the audio from the original file, and
    # store the result in Simpsons.mp4.
    build/ffmpeg -i The\ Simpsons\ Movie\ -\ Trailer.mp4 -vf scale=iw*.5:ih*.5 -vcodec h264 -acodec copy Simpsons.mp4

The source MP4 file can be downloaded from [here](http://www.mp4point.com/the-simpsons-movie-trailer/).

Ready, set, go!

# Requirements
For this build, you really only need the following:

 * Linux machine - but may work on other OSes.
 * GCC Compiler - with C/C++ support, should be relatively recent.
 * YASM x86/amd64 assembler
 * Make
 * BASH
 * Python 2 or 3 (for custom build option script)
 * Autoconf (maybe)

No external libraries are needed - if we need any libraries, we will be building them ourselves and explicitly avoiding any system libraries.

# Background
The modern day FFMPEG distribution includes the following libraries:

 * libavcodec - codec handling
 * libavdevice - audio/video drivers for recording, playback, capturing, etc. (webcam is a particular example)
 * libavfilter - filters for your video and audio once it has been decoded
 * libavformat - mux and demux handler (e.g. MP4 container file format)
 * libavresample - audio resampling
 * libavutil - utilities library for FFMPEG. **Always built and required.**
 * libpostproc - ???
 * libswresample - (better?) audio resampling
 * libswscale - image/video scaling

When enabling/disabling features in FFMPEG, configuration for each of these libraries are updated in order for the correct features and tools to be built.

That said, there are some capabilities that are NOT included in FFMPEG. For our example, H.264 encoding is not handled at all in FFMPEG - instead, it is handled with another library called libx264, which provides optimized H.264 encoding for FFMPEG.

More likely than not, your encoding/decoding of a certain codec may very well require external libraries in order for them to work. For a rough idea of what's out there, run:

    ./configure -h | grep coding

# Guide
Steps are long, but depending on your computer build times may not be too bad. Again, we are trying to build a very minimalist FFMPEG here!

1. **Download and Install libx264**

   First things first, we need a library to handle encoding H.264. Note that if you are not doing anything special (e.g. you are just reading in H.264 data, and not doing any conversions or filtering/resizing), you do NOT need this library. Instead, `-vcodec copy` should work just fine for you!

   Download libx264 [here](http://www.videolan.org/developers/x264.html). You'll want the latest git snapshot for the latest fixes.

   Extract libx264 to a separate working directory, say `~/x264`. You should now have a folder resembling `x264-snapshot-YYYYMMDD-XXXX`. Enter that directory, and then type the following commands:

       mkdir build
       cd build
       ../configure --enable-static --disable-cli --disable-gpl --disable-opencl --disable-avs --disable-swscale --disable-lavf --disable-ffms --disable-gpac --disable-lsmash --disable-thread
       make -j4

   **NOTE:** If you want multithreading support, you'll need to remove `--disable-thread` from the options, and then add in the following FFMPEG `--extra-ldflags`: `-lpthread`.

   If everything works well, you should now have a `libx264.a` in your folder. This will be your libx264 static library to link with from FFMPEG. For convenience, copy this out of your build folder into your main x264 folder, as well as the necessary headers. Assuming `~/x264` is your main x264 folder:

       cp libx264.a x264_config.h ../*.h ~/x264

2. **Download and Install FFMPEG**

   Now you can go and install FFMPEG! To make things a bit easier, there's a script I wrote that will help you disable unnecessary options that may accidentally cause the build to become larger (and more dependent on your system's libraries)!

   Download FFMPEG from [here](http://ffmpeg.org/download.html), and then extract it to a separate working directory, e.g. `~/ffmpeg`.

   Then, download my script from my repo ([here]()) and place it within your FFMPEG source directory, e.g. `~/ffmpeg/ffmpeg-3.2.4/`. Name the filename `get_autodetect_options.py`.

   Run the following commands:
       
       mkdir build
       cd build
       ../configure --disable-all `python ../get_autodetect_options.py --opts` --enable-ffmpeg --enable-small --enable-avcodec --enable-avformat --enable-avfilter --enable-swresample --enable-swscale --enable-decoder=h264 --enable-encoder=rawvideo,libx264 --enable-parser=h264 --enable-protocol=file --enable-demuxer=mov --enable-muxer=rawvideo,mp4 --enable-filter=scale --enable-gpl --enable-libx264 --extra-cflags="-I../x264" --extra-cxxflags="-I../x264" --extra-ldflags="-L../x264"
       make -j4

   What do these options do? Breaking them down:
   
    * `--disable-all`: disable building everything - libraries and programs included.
    * `python ../get_autodetect_options.py --opts` - script that automatically extracts the 3rd party autodetected library dependencies and creates `--disable-FEATURE` options to disable them. More details below.
    * `--enable-ffmpeg` - enable the FFMPEG program.
    * `--enable-small` - optimize for final binary size (not speed)
    * `--enable-avcodec` - enable building libavcodec (codec support)
    * `--enable-avformat` - enable building libavformat (mux/demux support)
    * `--enable-avfilter` - enable building libavfilter (filter/resize support)
    * `--enable-swresample` - enable building libswresample (audio resampling support)
    * `--enable-swscale` - enable building libswscale (video/image resizing support)
    * `--enable-decoder=h264` - enable building libavcodec with H.264 decoding support
    * `--enable-encoder=rawvideo,libx264` - enable building libavcodec with raw video and H.264 (via libx264) encoding support
    * `--enable-parser=h264` - enable H.264 packet parsing - required for H.264 decoding
    * `--enable-protocol=file` - enable file read/write support
    * `--enable-demuxer=mov` - enable demuxing of MOV-type files (includes MP4)
    * `--enable-muxer=rawvideo,mp4` - enable muxing to raw video and MP4
    * `--enable-filter=scale` - enable scaling (resizing) filter for videos in libavfilter
    * `--enable-gpl` - enable use of GPL licensed code in FFMPEG/libav*
      * Required for libx264 usage - otherwise `configure` will silently remove it from the available encoders.
    * `--enable-libx264` - enable linking to libx264 library
      * Required for libx264 encoder - otherwise `configure` will silently remove it from the available encoders.
    * `--extra-cflags="-I~/x264" --extra-cxxflags="-I~/x264" --extra-ldflags="-L~/x264"` - add `CFLAGS`, `CXXFLAGS`, and `LDFLAGS` compiler options to FFMPEG's build to ensure that both `configure` and `make` will find our previously build libx264 static library.
      * From above note: if you are using `pthreads`, make sure to append `-lpthreads` to your LDFLAGS.

   At this point, if you set everything up correctly, you should now have a tiny little build of FFMPEG!

3. **Testing FFMPEG**

   Let's see if our FFMPEG has our requested features! Put the sample H.264/MP4 file in your build directory, and then run:
   
       # Resize "The Simpsons Movie - Trailer.mp4" to half its original width and height,
       # then re-encode the result to H.264, copy the audio from the original file, and
       # store the result in Simpsons.mp4.
       ./ffmpeg -i The\ Simpsons\ Movie\ -\ Trailer.mp4 -vf scale=iw*.5:ih*.5 -vcodec h264 -acodec copy Simpsons.mp4

   If all goes well, you should now have a smaller Simpsons.mp4 to watch on your favorite media player, with sound and everything!

# Results
The resulting build is nice and tiny, and has minimal dependencies:

    albert@debian:~/ffmpeg/ffmpeg-3.2.4/build$ ls -lh ffmpeg
    -rwxrwxrwx 1 albert root 3.1M Apr  5 00:57 ffmpeg
    albert@debian:~/ffmpeg/ffmpeg-3.2.4/build$ ldd ffmpeg
    	linux-vdso.so.1 (0x00007ffd5df70000)
    	libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f4464ae2000)
    	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f4464737000)
    	/lib64/ld-linux-x86-64.so.2 (0x00007f4464de3000)
    albert@debian:~/ffmpeg/ffmpeg-3.2.4/build$ 

If you want to completely eliminate dependencies, add `-static` to your `configure`'s `LDFLAGS`. Note that your executable will grow by a few MBs, so beware!