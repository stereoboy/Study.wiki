## References
* [How to use command line to change volume?](https://unix.stackexchange.com/questions/21089/how-to-use-command-line-to-change-volume)
  * https://unix.stackexchange.com/questions/21089/how-to-use-command-line-to-change-volume
* https://linux.die.net/man/1/amixer
  ```
  amixer -D pulse sset Master 70%
  ```
* How To Change Default Audio Device on Ubuntu via Command Line
  * https://devicetests.com/change-audio-device-ubuntu-command-line
## GUI Tool `pavucontrol` for control Pulse Audio Sound Server
* https://devicetests.com/change-audio-device-ubuntu-command-line
```
sudo apt-get install pavucontrol
```
## Alsamixer
[<img src="https://img.youtube.com/vi/5432YL29twA/0.jpg" alt="drawing" width="320"/>](https://youtu.be/5432YL29twA)
```
$ sudo apt-get install alsa-utils
$ alsamixer
```
* <F6> to select Device
* <F5> to select Type

## Audio Recorder
* Install
  * https://itsfoss.com/record-streaming-audio/
  * https://ubuntuhandbook.org/index.php/2022/04/install-audio-recorder-ubuntu-2204/
* Tutorial
  * file:///usr/share/audio-recorder/timer-syntax.html
* Use google translate
  * https://translate.google.com/?sl=ko&tl=en&text=Couldn%27t%20find%20any%20VR%20Headset&op=translate
```
sudo apt-get install audio-recorder
```

* record audio-out


## Audio Samples
* https://freewavesamples.com/sample-type/synthesizer/organs
* https://pixabay.com/sound-effects/search/sci-fi/?manual_search=1&order=None