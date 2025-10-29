# Design Doc

Developers are used to debug apps with their eyes, sometimes analysing thousands of lines of logs.<br>
But what if you could *hear* what your app is doing? Unlock a totally new way of debugging, by using a powerful sense: your hearing sense!

Think: Logs, but audible!

## Basics

Let's say you have an app that needs to make multiple network requests, and then show the data to the user. Requests can fail. You might have logs:

```kotlin
if (response.isError()) {
  Log.w("Puppies", "could not load puppies")
} else {
  Log.d("Puppies", "${puppies.size} puppies loaded successfully!")
}
```

With sounds, it could look like this:

```kotlin
if (response.isError()) {
  SoundDebugger.play(Sounds.bad)
} else {
  SoundDebugger.play(Sounds.good)
}
```

Of course this can be done for any kind of events you can imagine. To add even more fun: you can define the sounds yourself!

## Feature Ideas

Ideas for main features:

- play a sound
- stop a sound
- stop all sounds
- global mute/unmute
- tags:
  - group sounds by tags
  - mute/unmute a tag
- transformations:
  - repeat sounds (forever, or a few times)
  - modify volume over time
- "hotness": play a sound that gets louder when more events occur, and more quiet when less events occur

Ideas for sound sources:

- built-in: `bad`, `good`, `amazing`, `catastrophe`…
- audio files: mp3, wav, ogg, opus…
- URLs to audio files
- tones: define a tone by its frequency, e.g. 440Hz for A ([Wikipedia: Piano key frequencies](https://en.wikipedia.org/wiki/Piano_key_frequencies))
- sounds of a [Geiger counter](https://en.wikipedia.org/wiki/Geiger_counter)
- Text-to-Speech (TTS) - make your app talk to you, literally!
- MIDI

## Platforms

I'd love to support as many platforms as I can, but lets see how many are feasible. Let's prioritise:

1. Android
2. iOS
3. JVM
4. JS
5. Native
6. WebAssembly

## Use Case Ideas

- play sounds on key moments
- Compose: hear recompositions
- network requests
  - good/bad sounds based on success status
  - hear how long network requests take
- Kotlin Coroutines: make `Flow`s audible

## API Considerations

Let's keep it simple, but flexible.

I like [Coil's API](https://coil-kt.github.io/coil/), and there are some similarities between sound debugger and Coil:

- both serve media files (sounds vs. images)
- media files might need to be loaded first (from disk, network, …)
- cached / preloaded data
- multiple platforms
- media transformations
- change options globally, e.g. at app startup

So let's get inspired by Coil a lot! I hope [Colin White](https://github.com/colinrtwhite) approves 😄