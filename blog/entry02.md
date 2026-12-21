# Entry 2
##### 12/20/26

## Content
In Entry 1, my next step was to keep experimenting with Howler.js and find out what alarm audio I like best. This time I stopped just reading the [Howler.js documentation](https://github.com/goldfire/howler.js#documentation) and tested things in my own code. The first problem I hit was that the browser blocked my sound from playing when the page loaded. I learned that audio only plays after the user interacts with the page, so I had to start every sound from a click instead of on page load. That changed how I set up my [Howler Practice HTML](https://github.com/williamc6272/sep11-freedom-project/blob/main/tool/howler-practice.html), since my play button now does the work. Next I used the onload and onloaderror callbacks to check whether my audio file actually loaded before I tried to play it. This helped because I could see that the problem was playback, not a broken file. I used an [alarm clock](https://actions.google.com/sounds/v1/alarms/alarm_clock.ogg) from the [Developer sound library](https://developers.google.com/assistant/tools/sound-library/alarms) provided by Google as my test sound.
```
var sound = new Howl({
  src: ['https://actions.google.com/sounds/v1/alarms/alarm_clock.ogg'],
  volume: 0.5,
  loop: true,
  onload: function () { show('loaded'); },
  onloaderror: function () { show('load error'); }
});
[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
```
I also tried fade() to see if my notification could build up gradually instead of blasting at full volume. It worked, and it made me think a soft sound is better for a reminder that plays often. Along the way I noticed that volume() and the volume property do not behave exactly the same, and that setting volume in the options is easier when there is only one sound. The most useful thing I learned was that play() returns an ID. If I save that ID, I can fade or stop that exact sound later, even when several sounds are playing at once.
```
var soundId = sound.play();          // save the id
sound.fade(0, 0.5, 2000, soundId);   // fade that specific sound
```
I wonder if I can store that ID so the same notification can be stopped when a timer is reset, and whether mobile browsers will let the alarm play when the screen is locked. My next step is to test new audios to see what I like best for my project.

## EDP
I am still researching, but now I am testing instead of only reading. I explored playback in the [Howler.js documentation](https://github.com/goldfire/howler.js#documentation), found that browsers block audio until a click, and tested callbacks, fading, and sound IDs in my [Howler Practice HTML](https://github.com/williamc6272/sep11-freedom-project/blob/main/tool/howler-practice.html). I used an [alarm clock](https://actions.google.com/sounds/v1/alarms/alarm_clock.ogg) from the [Developer sound library](https://developers.google.com/assistant/tools/sound-library/alarms) as my test sound. Next I will test more audios and then plan how the sound connects to my timer.

## Skills
#### Testing Instead of Assuming
I learned that reading the docs was not enough, because the browser blocking audio was something I only found by running my own code. Outside of this project, this will help me check my work instead of trusting that it works.

#### Debugging
I used onload and onloaderror to figure out whether my sound loaded or failed, which helped me find the real problem. Outside of this project, this will help me track down bugs in other code.

#### Research Skills
I used the [Howler.js documentation](https://github.com/goldfire/howler.js#documentation) and the [Developer sound library](https://developers.google.com/assistant/tools/sound-library/alarms) to learn how fading, callbacks, and sound IDs work. Outside of this project, I can use this to teach myself new tools.

## Summary
I tested Howler.js in my own code and learned that browsers block audio until the user clicks, that callbacks tell me if a sound loaded, that fading works, and that play() returns an ID so I can control one sound at a time. My next step is to test different audios and pick the one I like best.
