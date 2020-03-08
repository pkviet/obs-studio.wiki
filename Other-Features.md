***

### Table of Contents:
* [Asio Capture](#Asio-capture)
* [VST3 filters, Rematrixer plugins](#VST3-filters,-rematrixer-plugins)
* [SRT Streaming](#SRT-streaming)

***

# **Asio Capture**    
ASIO devices can be captured. Just add an ASIO source from Sources dock and select your ASIO device.   
See [the wiki in obs-asio repo](https://github.com/pkviet/obs-asio) for further details and in particular explanations on how to capture ASIO outputs with the help of asio virtual audio drivers.       

# **VST3 filters, Rematrixer plugins**
Plugins by Andersama ! kudos to him.    

The _rematrixer plugin_ allows to mix the channels of an audio source:    
**ex:** swap L and R channel, mix them with whatever weight one wishes etc ... 
It is available as an audio filter to any audio source (see picture below).     

_VST3 and VST2_ processed with the help of Juce Library are also available as _filters_ (see picture below).   
They are probably more stable than the original VST filter. (Feedback welcome.)    

![](https://i.imgur.com/IocONcG.png)

# SRT Streaming
SRT streaming can be achieved using the Cusom FFmpeg Recording output.   
Check here my detailed explanation:  
[obs wiki entry](https://github.com/obsproject/obs-studio/wiki/Streaming-with-srt-protocol#option-2:-stream-srt-using-the-custom-ffmpeg-record-output)