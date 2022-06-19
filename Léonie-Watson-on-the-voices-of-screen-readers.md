Léonie Watson is an expert in the field of accessibility on the web; the Director of TetraLogical; a member of the W3C Advisory Board; co-Chair of the W3C Web Applications Working Group; and a member of the BIMA Inclusive Design Council. for the weekly nerd she came to the HvA to give a talk about accessibility on the web, the state of screenreader voices and neural speech synthesis and writing better content for screen readers. In this article I look further into a few of the topics Léonie talked about.

## Screen reader voices
A screen reader is able to read and interpret content on the screen (images, text, links, etc.) and translates it into a format that visually impaired people can use. What I did not know was that screen readers have certain voices. It sounds logical when you think about it, you can pick a voice for a lot of VUI's, like car navigation for example. Léonie showed us some of the voices that you can pick from when using a screen reader. Most languages have options between male and female voices. Some languages like english also have support for accents like British, American or Scottish. She told us that while screen reader voices are getting better and more 'human' sounding, there was still a lot of work to do. When listening to the voices she played for us, I completely agreed. All of the voices were very robotic sounding and even hard to listen to in some cases. 


<img width="800" alt="Screenshot 2022-06-17 at 17 31 27" src="https://user-images.githubusercontent.com/74241562/174330130-86457c05-417c-4418-8853-be7bade44471.png">


### Gender neutral voices
Something I also found very interesting is the creation of gender neutral voices in a screen readers. Léonie showed us a gender neutral voice called Q, which was made by combining male and female voices. It got me thinking about why we gender AI systems and virtual assistants and why we feel the need to humanise them with names and voices. Q was created in collaboration with Copenhagen Pride, Virtue (a creative Agency). Equal (An organisation focused on innovative, responsible, and inclusive artificial intelligence) and Koalition (a digital agency). It was created to end gender bias in virtual assistants and AI. They believe tech companies gender AI assistants to make the consumer feel more comfortable with the product. They feel this undoes the work to step away from society's binary perceptions of gender.


### SSML
Speech Synthesis Markup Language is a markup language made for speech synthesis applications. It allows you to customise the voices in speech synthesis applications. Not only can you pick a voice in bunch of different languages, it allows you to add things like punctuation, pauses in text, correct formatting on acronyms and dates. Léonie mentioned in her talk that all text sound the same to her, it does not matter if she's listening to an email from a colleague or an article about a horrible disaster, it all sounds the same. Besides that screen readers often have a hard time with things like acronyms and abbreviations. Something that is also still complicated is dates and times, because there are multiple different ways to format dates and time and that changes per region screen readers do not always get it right. SSML could help to fix that by using the `say-as` element, this element lets you pick essentially a couple of different ways to say a piece of text with the `interpret-as` attribute. So `cardinal` in the case below here will pronounce 12345 as twelve thousand  three hundred and forty five. Other values are 

+ `Ordinal` Which would pronounce '2' as 'second' and '3' as 'third'
+ `Characters` Which would pronounce 'walk' as ' W A L K'
+ `Fraction` Which would pronounce '2+1/2' as 'two and a half'
+ `expletive or bleep` Which would pronounce something as '****'
+ `Unit` Which would pronounce '5 foot' as '5ft'
+ `Verbatim ` or `spell-out` Which would pronounce 'abcd' as 'A B C D'
+ `Date` Which also takes `format` and `detail` and looks like  this:

```
<speak>
  <say-as interpret-as="date" format="yyyymmdd" detail="1">
    1960-09-10
  </say-as>
</speak>
```

With the `detail` attribute you can set the spoken form of the date and controls whether the year is pronounced or if that is not necessary.


+ `Time` Which also takes `format` and looks like this: 

```
<speak>
  <say-as interpret-as="time" format="hms12">2:30pm</say-as>
</speak>
```

Format takes a couple characters codes:

+ `h` for hour
+ `m` for minute
+ `s` for seconds
+ `Z` for timezone
+ `12` for 12hr clock
+ `24` for 24hr clock

As you can see, telling Speech Synthesis applications information like this can be incredibly useful to people who rely on it. Besides `say-as` and `speak` SSML has a lot of other features:

+ `audio` which support audio files of spoken text
+ `p` and `s` for paragraphs and sentences 
+ `sub` which takes `alias` and replaces the written text with whatever is put inside `alias`
+ `mark` which is empty but used to create a specific marker in the text
+ `prosody` which can be used to customise pitch, rate and volume and can be used to lower the voice pitch or slow down a sentence.
+ `emphasis` which takes `level` and can be used to add or remove emphasis to a sentence.
+ `par` which makes it able to play multiple media elements at once. You can set the time it starts, sound level and fading of different sounds.
+ `phoneme` is used to create custom pronunciations of word inline
+ `voice` which allows you to use more than one voice in a text, interestingly you can give it a `gender` attribute which take `male`, `female` or `neutral`
+ `language` in which you can set a custom language and even have multiple languages in a single text

I did not know there where so many possibilities with SSML and when it comes to accessibility it can be really vital that a screen reader pronounces a date the correct way and I hope that we start thinking about these things when it comes to accessibility in the future. 

## Sources

- I Used The Web For A Day Using A Screen Reader. (2018, 19 December). Smashing Magazine. Geraadpleegd op 17 juni 2022, van https://www.smashingmagazine.com/2018/12/voiceover-screen-reader-web-apps/

- Q. (2022, 19 januari). Gender Less Voice. GenderLess Voice. Geraadpleegd op 17 juni 2022, van https://www.genderlessvoice.com/

- Google. (z.d.). Speech Synthesis Markup Language (SSML) | Cloud Text-to-Speech Documentation |. Google Cloud. Geraadpleegd op 19 juni 2022, van https://cloud.google.com/text-to-speech/docs/ssml

- Notes on synthetic speech - Tink - Léonie Watson. (2021, 12 september). Tink - Léonie Watson - On Technology, Food & Life in the Digital Age. Geraadpleegd op 19 juni 2022, van https://tink.uk/notes-on-synthetic-speech/


