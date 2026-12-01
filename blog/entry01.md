# Entry 1
##### 11/16/26
## Content
For my final freedom project, I decided to focus on math and an alarm. I chose this topic because I want to create something that helps people feel more refreshed and ready to start their mornings. My idea is to combine math questions with an alarm so people can wake up their brains by solving simple problems. I am also going to use [Howler.js](https://howlerjs.com/) to add sound effects and alarm sounds to my project. Howler.js will allow me to control when the alarm plays and when it stops. I will use the JavaScript skills I have learned in class, including basics, conditionals, functions, and arrays, to make everything work together. In my learning log, I explored Howler.js and learned how it can play audio files using JavaScript. I practiced using `play()`, `pause()`, and `stop()` to control sounds according to how they were supposed to use in the [howler document](https://github.com/goldfire/howler.js#documentation). I also explored `.volume(0.5)` and learned that volume can be adjusted from 0 to 1. One of my other experiments was creating two functions called fadeIn() and fadeOut(). I used sound.fade() to gradually change the volume instead of having the sound suddenly start or stop. In my fadeIn() function, I set the volume to 0, played the sound, and used a fade to gradually increase the volume. I also experimented with fading the sound out over time in my [Howler Practice HTML](https://github.com/williamc6272/sep11-freedom-project/blob/main/tool/howler-practice.html). This helped me understand how functions can control different audio features in Howler.js.
```
<script>
var sound = new Howl({
  src: ['https://actions.google.com/sounds/v1/alarms/alarm_clock.ogg'],
  volume: 0.5
});
function fadeOut() {
  sound.fade(sound.volume(), 0, 2000);
}

function fadeIn() {
  sound.volume(0);
  sound.play();
  sound.fade(0, 0.5, 2000);
}

</script>
```
I looked into Howler Audio Sprites and how different sounds can be played from one audio file. I started thinking about how I could use different notification sounds when the timer goes off and possibly allow users to choose their own sounds. This led me to the [Developer sound library provided by Google](https://developers.google.com/assistant/tools/sound-library/alarms) where I explored different alarm sounds and now have an idea of what sound I would like to use for the final project. For my final project, I plan to combine everything I have learned with the JavaScript skills we practiced in class, including variables, conditionals, functions, and arrays. I want to create an alarm that plays a sound and gives users math questions to answer before they can turn it off. I also want to explore adding different alarm sounds and possibly allowing users to choose which sound they want. My next step is to continue experimenting with Howler.js and find out what alarm audio I like best to be prepared to implement it into my SEP 11 Project.







## Engineering Design Process
The first step of my engineering design process is identifying the problem I want to solve. I noticed that some people struggle to wake up feeling refreshed in the morning, so I came up with the idea of creating an alarm that requires users to solve math questions to turn it off. Next, I will research and explore different ways to build my project using JavaScript and Howler.js. I will also watch videos and tutorials about Howler.js to understand how its features work and how I can use them in my project. After researching, I will plan how the alarm, math questions, and sounds will work together. Then, I will begin creating my project, testing its different features, and fixing any problems I encounter. Finally, I will make improvements based on my testing to make sure the alarm works properly and provides a better morning experience for users.

## Skills

#### Using Audio Sprites
I learned how audio sprites allow multiple sounds to be stored in one audio file and played separately. For example, I explored how I could use different sounds for notifications and alarms in my project. Outside of this project, I could use this skill when creating other websites, games, or applications that need multiple sound effects.

#### Critical Thinking
I have improved my critical-thinking skills by learning how to break down problems and figure out possible solutions. For example, while planning my alarm, I had to think about how the math questions would work with the alarm and what should happen when a user answers incorrectly. Outside of this project, I can use critical thinking to solve problems in school, make decisions, and work through challenging 

#### Research Skills
I have improved my research skills by exploring the Howler.js documentation and looking at examples to understand how its features work. For example, I researched how to use .play(), .pause(), and .stop() to control audio. Outside of this project, I can use these research skills to learn unfamiliar topics, complete school assignments, and teach myself new things.

## Summary
Overall, I learned skills that I can use for more than just this project. I got better at figuring things out on my own, researching things I don’t understand, and learning how to use new tools like Howler.js. I know I can use these skills in future projects, school, and everyday situations.


[Next](entry02.md)

[Home](../README.md)
