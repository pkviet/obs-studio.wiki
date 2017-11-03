# **Usage**  

For more info and guides on using OBS-Studio, please refer to [Obs-Studio website](https://obsproject.com/) and its [wiki](https://github.com/jp9000/obs-studio/wiki).   

**Multichannel audio** :    
* Settings > Audio : check the box 'Advanced: enable Multichannel Audio Recording and Streaming'  
* This will add multichannel entries in the Channels list. Select the relevant channel layout (ex: 7.1 or 5.1)  
* IMPORTANT: make sure to select the same channel layout as your input (if you have a 4.1 audio source do not select 7.1). If you don't, channel mixing may (or may not) occur. There is an automatic channel rematrixing when either downmixing or upmixing is mandated by a difference in channel layouts between source and output. This channel rematrixing mixes channels in general.  Or it can remove a channel (ex: 7.1 source to 8.0 output removes the LFE channel).
* standard rtmp streaming: works out of the box.
* rtmp or mpeg-ts streaming with aac or opus from ffmpeg : 
    * Go to Settings > Output > Output Mode: Advanced  > Recording tab > Custom Output (FFmpeg) > FFmpeg Output Type: Select Output to URL . 
    * Container format: mpegts or flv (for rtmp). 
    * audio encoder settings:  
        * if encoder is aac (for mpegts or rtmp): the channel_layout needs to be specified for 8.0 , type the option channel_layout=octagonal (to avoid ffmpeg confusing it with 7.1);  
        * if encoder is libopus (only for mpegts): for 8.0 and 16.0 channel layouts, type the option mapping_family=255
        * beware, there are two opus encoders: libopus and opus (native ffmpeg encoder); use libopus only.


**Dynamical Variable Bitrate**:
* What this feature does : it lowers the bitrate of the x264 video encoder whenever stream congestion is detected. When the congestion ends, it increases the bitrate up to its initial value.  
* Settings > Output > Output Mode: Advanced
* Streaming tab > check box 'Dynamic Variable Bitrate'
* OBS-Studio has a frame dropping feature which activates when stream congestion is detected; it can work along the Dynamical Variable Bitrate which activates earlier when a congestion is detected. Or it can be disabled if one prefers so for some reason. If frame dropping is enabled (default), the client player will miss obviously some frames. If frame dropping is disabled, the client player will experience frozen frames and maybe accelerated frames. In my case-use where continuity of the stream is paramount, frozen frames are not an issue while dropped frames are.  
* On release 20.1.0 : to disable frame drops: Settings > Output > Output Mode: Advanced > Streaming tab > check box 'Disable Frame Drops'
* On release 20.1.1 : the disabling of frame drops has been replaced by a frame drop increased threshold (1 min instead of 700 ms). This is experimental; my goal is to test under extreme network conditions with unstable bandwidth. 
