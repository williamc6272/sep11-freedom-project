# Tool Learning Log

## Tool: **Kaboom**

## Project: **Math Mind Refresh Timer**

---

### 10/26/26:
* Tinkered with beginer code on Playground of Javascript.
    * Tinkered with `pos(0, 80),` too change position of the pacman chasing the ghosts.
    * Saw many arrays designed for the npcs being the ghosts and the player
    * Uses sprite to add ghost
    * I wonder if sprite is also used to animate the player
* Observed through (Cli link)[https://www.npmjs.com/package/create-kaboom] saw a starting script of javascript code to help start a kaboom project 
* The characters come from pngs and added sprite to animate like rotate
* In kaboom strings can be used to define behaviors for certain groups
    * Can there be a limit for using a string like for example can the ghost be friendly and aggresive depending on the scenario?
* One challenge I have for this is `readd(greenBean)` what if user only wants a specific green beam to be re added is there another way to readd certain green beans?
* Next I will use Howler as Kaboom is mainly a game coder and my idea isn't really a game but rather an app that helps a user isn't meant to be fun rather helpful.

## Learning log 2
### 11/9/26:
* Switched to Howler because my project is more of an app than a game.
* Explored through the Howler Audio Sprite videos which reveal different sounds and beats.
    * You can click a section of  waveform to play the sprite so you can make infinite sprites go of back to back.
* Learned Howler can play audio files using Javascript 
    * Learned to play a sound you use `sound.play();`
    * To pause a sound `sound.pause();`
* Explored `.volume(0.5)` and learned that volume can be adjusted from 0 to 1.
* Compared `.play()`, `.pause()` ,`.stop()` to see different way to control audio
* I wonder if I can make different sounds play dependning on wether the users sleeping timer goes off.
* Considered how I could use different sounds for when a timer goes off.
* I wonder if I can let users choose thei own notification sounds.
* Next I will expirement and explore the howler.js documentation with its features to understand what it can do more clearly and how I could potentially use it in my project.

## Learning log 3
### 11/23/26:
* Explored the official Howler.js documentation to understand more of its features and how to use them in JavaScript.
* Looked through the Quick Start section and learned that you create a sound using new Howl() and provide an audio file through src.
* Explored different playback options:
   * Learned that volume controls how loud the audio is, from 0 to 1.
   * Learned that loop: true makes a sound repeat automatically.
   * Learned that rate() changes the playback speed, with 1 being normal speed.
* Discovered Audio Sprites, which allow one audio file to be divided into smaller sections that can be played separately.
* Learned that Howler.js can control multiple sounds at once and can also change individual sounds.
* Explored the fade() method, which gradually changes the volume over a certain amount of time.
* I wonder if I can use the fade feature to make notification sounds gradually get louder instead of playing at full volume immediately.
* I also wonder if I can let users choose different sounds for their timer notifications.
* Next I will experiment with the Howler.js code and test different audio features to see how they would work in my project.

## Learning Log 4
### 11/30/26
* Tested Howler.js in my own code instead of just reading the docs, creating a sound with new Howl() and loading an audio file through src.
* Found that browsers block audio until the user interacts with the page, so I had to trigger sounds from a click rather than on page load.
* Used onload and onloaderror callbacks to check whether the audio file actually loaded before trying to play it.
* Tried `fade()` with `fadeFrom: 0` to see if notification sounds could build up gradually, and confirmed it works.
* Experienced that `volume()` and the volume property behave slightly differently, and that setting volume in options is easier for a single sound.
* Learned that using an id with `play(id)` lets me control individual sounds when several are playing at once.
* Learned that the `play()` method returns an ID, which I need to save if I want to stop or fade that specific sound later.
* I wonder if I can store the returned sound ID so the same notification can be stopped when a timer is reset.
*  I wonder if mobile browsers will allow the timer sound to play when the screen is locked.
*  Next I will test new audios to see what I like best for my project

## Learning Log 5
### 12/7/26
* Used the Google Assistant sound library (https://developers.google.com/assistant/tools/sound-library/alarms) to preview and test different alarm sounds for my timer notification.
* Compared the alarm options to pick ones that felt calm but noticeable for a refresh reminder.
* Used an audio sprite so one file holds multiple sounds, and played each section with sound.play('laser') instead of loading separate files.
* Found that stop() alone cuts a sound off abruptly, so I used fade(1, 0, 500, id) before stopping for a smoother ending.
* Confirmed that saving the ID returned by play() lets me fade or stop that exact sound when the timer resets, since every method takes an optional id.
* Learned that duration(id) returns the length in seconds, and that passing an id gives the sprite's length instead of the whole file.
* Learned that preload: false means I have to call load() myself, and that state() tells me whether a sound is unloaded, loading, or loaded.
* I wonder if a short, soft sound works better than a loud one for a reminder that plays often.
* I wonder if I can give users a small set of sounds to pick from using the sprite sections.
* Next I will test the lock screen behavior on mobile and build a simple sound picker into my timer.

## Learning Log 6
### 12/14/36
* Went back into the howler README for the global Howler object stuff I skipped the first time.
* Found `Howler.usingWebAudio` tells you which engine is actually running — mine was true on desktop.
* Learned that `html5: true` only keeps a pool of 10 audio elements, so extra sounds get cut off. Might explain a test sound I blamed the file for.
* Found `onend` fires when a sound finishes on its own, unlike `onstop` when I stop it. Want to use it to clear my "ringing" state instead of guessing a timeout.
* Found `onplayerror` for when the browser refuses playback — the silent failure I would have missed.
* Tried `unload()` and confirmed `state()` goes back to unloaded.
* I wonder if `onend` still fires when the tab is in the background.
* Next I will check usingWebAudio on mobile and add `onend` to the timer.
<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
