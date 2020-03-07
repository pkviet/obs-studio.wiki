# **Usage**  

For more info and guides on using OBS-Studio, please refer to [OBS-Studio website](https://obsproject.com/) and its [wiki](https://github.com/jp9000/obs-studio/wiki).   

***

### Table of Contents:
* [Multichannel audio (Surround sound)](#Multichannel-audio-(Surround-sound))
* [Master Mixer and Inputs Mixer](#Master-mixer-and-inputs-mixer)
  * [Master Mixer](#Master-mixer)
  * [Input Mixer](#Input-mixer)
* [Asio Capture](#Asio-capture)
* [VST3 filters, Rematrixer plugins](#VST3-filters,-rematrixer-plugins)
* [SRT Streaming](#SRT-streaming)

***

## **Multichannel audio (Surround sound)** :  
* This fork supports up to 16 channels in streaming and recording. This works on Twitch though not officially supported, provided one uses reasonably up-to-date browsers (chrome / firefox / safari / edge). 
* Example: stream a music gig in 7.1 
* Just go to `Settings > Audio >  Channels` dropdown : just select the speaker layout you want (ex: 7.1, 5.1 etc)   

![](https://i.imgur.com/eQQlrGD.png)

* You will have to restart obs for the new audio setup to be applied.    

* Go to `Settings > Output` ; audio bitrate can now be unlocked up to 1024 kb/s : it is necessary to increase the bitrate since there are more channels !   
In Output > Simple mode, one has :    

![](https://i.imgur.com/ElGBX0J.png)

In Settings > Output > Mode: Advanced, go to Audio tab :    

![](https://i.imgur.com/LQ1tDYf.png)

* standard rtmp streaming: works out of the box.
* rtmp or mpeg-ts streaming with aac or opus from ffmpeg : 
    * Go to Settings > Output > Output Mode: Advanced  > Recording tab > Custom Output (FFmpeg) > FFmpeg Output Type: Select Output to URL . 
    * Container format: mpegts or flv (for rtmp). 
    * audio encoder settings:  
        * if encoder is aac (for mpegts or rtmp): the channel_layout needs to be specified for 8.0 , type the option channel_layout=octagonal (to avoid ffmpeg confusing it with 7.1);  
        * if encoder is libopus (only for mpegts): for 8.0 and 16.0 channel layouts, type the option mapping_family=255
        * beware, there are two opus encoders: libopus and opus (native ffmpeg encoder); use libopus only.

## **Master Mixer and Inputs Mixer**
One of the missing features of obs-studio for people interested in audio (music) is a Master Mixer in order to be able to monitor whether one track is peeking or not.   
This is a major feature of this fork of obs-studio.
For convenience we have added the ability to monitor not only the regular audio sources but also any of the tracks so that one is able to completely control one's mix.    

### Master Mixer
The Master Mixer is activated as an additional dock (Menu > View > docks).   

![](https://i.imgur.com/hiMSlEb.png) 

The Master mixer displays the 6 output tracks. There are a monitoring icon, a streaming icon and a record icon.   
* monitoring icon (white headsets icon): enables the monitoring of the track;
* streaming icon (green telco tower): selects the track for streaming (a single track can be selected).
* record icon (red button): selects the track for recording. With a container compatible with multi track such as mkv or ts (mpegts), several audio tracks can be recorded.    

![](https://i.imgur.com/UbjUXXG.png)

Right-click on each track: audio filters can be applied to them ! Compressors, limiters, expander, etc !!!

![](https://i.imgur.com/ob71EWC.png)

### Input Mixer

The input mixer displays the levels of all audio sources.    
The levels displayed are post-fader and post-filter.
In the next picture one can see several icons which are activated by right-cliking on each meter for each source (on default they are hidden):    
* monitoring icon (white headsets icon): enables the monitoring of the audio source;    
* 6 numbered buttons from 1-6: select the audio source for mixing in track 1 to 6.    

![](https://i.imgur.com/OrkPNvG.png)

## **Asio Capture**    
ASIO devices can be captured. Just add an ASIO source from Sources dock and select your ASIO device.   
See [the wiki in obs-asio repo](https://github.com/pkviet/obs-asio) for further details and in particular explanations on how to capture ASIO outputs with the help of asio virtual audio drivers.       

## **VST3 filters, Rematrixer plugins**
Plugins by Andersama ! kudos to him.    

The _rematrixer plugin_ allows to mix the channels of an audio source:    
**ex:** swap L and R channel, mix them with whatever weight one wishes etc ... 
It is available as an audio filter to any audio source (see picture below).     

_VST3 and VST2_ processed with the help of Juce Library are also available as _filters_ (see picture below).   
They are probably more stable than the original VST filter. (Feedback welcome.)    

![](https://i.imgur.com/IocONcG.png)

## SRT Streaming
SRT streaming can be achieved using the Cusom FFmpeg Recording output.   
Check here my detailed explanation:  
[obs wiki entry](https://github.com/obsproject/obs-studio/wiki/Streaming-with-srt-protocol#option-2:-stream-srt-using-the-custom-ffmpeg-record-output)