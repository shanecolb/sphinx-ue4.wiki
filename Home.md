# sphinx-ue4
A speech recognition plugin for Unreal Engine 4.  
This is essentially a port of the functionality of Pocketsphinx.

# How to use:
= Copy Plugins and Content folder into the project of your choosing.
- Open the project, and enable the Speech Recognition plugin.
- I have included within the Content folder, a configured demo asset. This blueprint showcases the speech recognition plugin.
_It is currently configured to listen for the phrases ("open browser", "close browser", "hello world"). If one of the spoken phrases is detected, then the phrase is logged to the screen._
- If the blueprint is unavailable, perform the following steps, in the blueprint of your choosing.

1. When the begin game event is fired, create a Speech Recognition actor, and save a reference to this actor.
![](https://drive.google.com/file/d/0BxR5qe2wdwSLS0Myc0xFdG5EakU/view?usp=sharing)

