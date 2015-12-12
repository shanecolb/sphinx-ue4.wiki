# sphinx-ue4
A speech recognition plugin for Unreal Engine 4.  
This is essentially a port of the functionality of Pocketsphinx.

# How to use:
* Copy Plugins and Content folders into the project of your choosing.
* Download and extract the following archive into the path "Content/model" within your project.
[Language Models](https://drive.google.com/file/d/0BxR5qe2wdwSLWEFwWVQybmU2SGs/view?usp=sharing)

![](http://i.imgur.com/sdKiB4s.png?1)
* Open the project, and enable the Speech Recognition plugin.
* I have included within the Content folder, a configured demo asset. This blueprint showcases the speech recognition plugin.
_It is currently configured to listen for the phrases ("open browser", "close browser", "hello world"). If one of the spoken phrases is detected, then the phrase is logged to the screen._
* If the blueprint is unavailable, I have included steps/screenshots that can be followed, to re-create the functionality:

## Blueprint Changes
1. When the Begin Game event is fired, create a Speech Recognition actor, and save a reference to this actor.
After this, bind a method to OnWordSpoken. (This method will be triggered each time a recognised phrase is spoken)
Lastly, ensure Shutdown is called during End Play.
![](http://i.imgur.com/EMFAAr2.png)

2. From a key event of 'I', call Init on the speech recognition actor. 
Init is passed an array of Recognition keywords. (this is explained later)
From a key event of 'S', call Shutdown on the speech recognition actor.

![](http://i.imgur.com/RXcmP0T.png)

3. Finally, the word spoken event will simply print the phrase to the screen.

![](http://i.imgur.com/tJSEbRs.png)

## Plans ahead
* **Adding additional languages:**  
Currently there exists a number of sphinx trained language models for languages other than English. If the language is supported by Unreal Engine 4, and there exists a trained model, then I will add it.
* **Improving the accuracy:**  
At the moment, my testing has seem been anecdotal testing of me, speaking into a microphone.
I wish to work on improving the accuracy. Either by tweaking of the parameters passed into Sphinx, or by the tweaking of the keyword tolerance values for the keyword Tolerance enumeration.

## Known Issues
At the moment, there is a minor issue, where a phrase is spoken eg "start game", and the phrase is not detected.
The phrase is then spoken again, and then both phrases are detected.
Eg. "start game" "start game"