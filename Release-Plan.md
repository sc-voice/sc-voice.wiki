This page documents planned features for SuttaVoice Voice Assistant

NOTE: Release notes for published releases are https://github.com/sc-karl/sc-voice/releases

## V0.9.2 (31 Dec 2018)

#### Features

- :heavy_check_mark: Modal dialogue box for introducing SCV
- :heavy_check_mark: New SCV page layout from [Aminah](https://discourse.suttacentral.net/t/a-little-help/11566/30) 


#### Bugs

* :heavy_check_mark: Android css issues. Screenshots [here](https://discourse.suttacentral.net/t/sc-voice-the-road-to-v1/11426/159?u=aminah). (shift to v1 if labour intensive)
* :heavy_check_mark: (DEV) suppress HTTP header warning in express that was cluttering logs
* :heavy_check_mark: Amy pronounces “Jeta” with a short “e”, but it should be a long one.
* :heavy_check_mark: Amy pronounces “Gotama” with a short “o”, but it should be a dipthong.
* :heavy_check_mark: *Ajātasattu Vedehiputta:* The two *e* ’s in *Vedehiputta* could maybe do with the same dipthong as *Jeta’s Grove* —DN 2 section 2 segment 3
* :heavy_check_mark: *Ajita Kesakambala:* For the *e* in *Kesakambala* as above—DN 2 section 2 segment 18
* :heavy_check_mark: *Pūraṇa Kassapa:* The *u* in *Pūraṇa* is spoken short; can we make it longer? By contrast the end- *a* is spoken long and should be short—DN 2 section 2 segment 8
* :heavy_check_mark: *Makkhali Gosāla:* The *o* in *Gosāla* could be treated the same way as in *Gotama* —DN 2 section 2 segment 13
* :heavy_check_mark: 1,250 is mis-pronounced as 'one two hundred fifty'
* :heavy_check_mark: “study”: It returns two results, Thig 9.1 (which contains the keyword), and SN 55.53—and in the latter I can’t see the word “study” anywhere. (documented feature)
* :heavy_check_mark: Aditi MN 10, section 11, segment 3: is garbled 
* :heavy_check_mark: SN 22.59 section 2 segment 33 ‘etaṃ mama, esohamasmi, eso me attā’”ti?: The letter “e” occurs in etaṃ, and twice in eso, and to my understanding it should be pronounced in the same way in both cases—but it isn’t. etaṃ sounds just as expected, but in eso the “e” sounds rather dull (I don’t know the right words to describe these things).
* :heavy_check_mark: SN 22.59 section 2 segment 45 nesohamasmi, na meso attā’ti: same problem with the “e”, correct in neso, and otherwise in meso. Amazing: In segments 46, 48, and 49 she gets it all right!
* :heavy_check_mark: Amy mispronounces "unfueled"
* :heavy_check_mark: SN 22.59 section 2 segment 8 ‘evaṃ me rūpaṃ hotu, evaṃ me rūpaṃ mā ahosī’ti.: the mā is pronounced as māha. It is clearly distinct from the following ahosī, so it’s not the two words blending into one another. The same occurs repeatedly in this text.
* :heavy_check_mark: Pali pronunciation errors from Bhante Sujato's table. [See aditi.js](https://github.com/sc-voice/sc-voice/blob/master/test/aditi.js)
* :heavy_check_mark: DN34:1.2.33 "2." Aditi speaks "." as "dot"
* :heavy_check_mark: DN34:1.3.1 Aditi mispronounces visesabhāgiyā, because of preceding comma
* :heavy_check_mark: numbers with periods embedded, like “1.4 million main wombs” in DN 2 section 6 segment 12.
* :heavy_check_mark: 1st as ist instead of first here?
* :heavy_check_mark: add slight pause between sections for emphasis
* :heavy_check_mark: "aa" is mispronounced as single "a". Each "a" should belong to a separate syllable.

## V1.0.0 (15 Jan 2019)

#### Features
* Audio cache garbage collection to meet disk quota.
* Autoplay from SC.
* Autoplay option on SCV. 
* SCV preferences in cookies.
- - - -
* Download search results for multiple suttas as a single MP3 for offline listening (Pali and/or translated).
* Add 1/4inch space between "Examples" and the dedication to give greater prominence/definition to both. 
* Search synonyms. I.e., find "bodhisattva|bodhisatta" for "bodhisattva". Also: karma, dharma


#### Bugs
* Multiple-section suttas (eg. mn1) stop playing after first section when played a from a "several results" search results page.
----
* HTML code show in text panel 
	* The html list element is shown in the text panel of [AN4.200](http://50.18.90.151/scv/index.html?r=0.8001901490597741#/?showId=false&iVoice=2&showLang=2&search=an4.200%2Fen%2Fsujato&maxResults=25&ips=3&lang=en). The same in SN 3.21 section 2 segment 5.
	* SN 22.59 section 2 segment 45, English “So you should truly see any kind of form at all—past, future, or present; internal or external; coarse or fine; inferior or superior; far or near: <em>all</em> form—with right understanding: ‘This is not mine, I am not this, this is not my self.’”—the html code is visible in the text.  I’ve double checked on the main site, and there it’s not—but this may be one of the rare instances that indeed there is a word emphasized with italics in the text!  The same occurs again in segment 49.
* MN 12 section 2 segment 31: and 50-51 warbling, especially long segments (no <breaks>)
* The name Sabbamitta only occurs twice in the canon.
* Raveena: keeping what they’ve learned. (says "earned")
* Search for DA21 returns AN1.992-1151
* Raveena mispronounces "unfueled"
* Amy pronounces "Buddha" in an Americanized way. 

## V1.1.0 (22-31 Jan 2019)

#### Features

* Russell reads current SC intro pages as per suttacentral.net/introduction
* Update segmented texts.
* Automate refresh of updated content on SCV server(s)
* Automate content update of sc-voices/suttas

## (TBD) V1.2.0 (Feb 2019)
* Include explanatory, introductory and other "non-sutta" content:
  * Explaining SCV & SC
  * Adding new Nikaya introductions (as available). 
  * Add blurb material.

## Backlog

The backlog documents items not committed to any release. Backlog items are prioritized in descending order within a category.

#### Features
* Offline SCV capability.
* Mobile app. 
* Update sc-voice/suttas to include Thig/Thag segmented text from Bhante Sujato
* [s]Option to auto-expand all details (or other click-reducing mechanism). Default is collapsed for the visually impaired.[/s] (should be redundant with release one). 
* (TBD) Download search results for multiple suttas as a multiple MP3s split by section to meet specified time limit
* Expand SN12.23
* SHIFT-Space on Previous/Next move to previous/next sutta in search results.
* Search history. 
* Show white background instead of dark
* Adding segmented Vinaya to SCV (as available)



#### Bugs
* In MN 11 section 2 from segment 109 on there occurs a few times the phrase Kiṃnidānā kiṃsamudayā kiṃjātikā kiṃpabhavā?. In segments 109, 115, and 117 Aditi doesn’t manage to properly pronounce the kiṃ in kiṃsamudayā.
* (pending discussion) thig5.8 should play, but doesn't (new segmented thig and thag are expected reasonably soon).
* Thig 13.5 only plays the introduction and then stops.
* Thag 5.10 plays only the nice bell and then nothing at all. It shows “loading” for ages, but nothing happens.
* DN 2 section 6 segment 12: Aditi speaks the whole segment as one word - hardly understandable (long segment, "AI in pain"); similar in section 35 segments 3 & 6 (not quite as bad).
* MN 10 section 11 segment 3, Pali: varying pitch, no breaks between words, doesn't pronounce all letters, reads "opening parentheses" and "closing parentheses" (long segment).
* AN 8.6 section 2 segment 7: Aditi raises pitch at "viseso"; in segment 54 the word occurs again: here she doesn't raise pitch, but speaks a short "e" instead of a long.
* MN 11 section 2 segment 29: Aditi raises pitch at "viseso".
* SN 56.11 section 2 segment 17: Aditi raises pitch at "asesavirāganirodho".
* MN 10 section 4 segments 7 ff (similarly certainly in other suttas on breath meditation), English (Amy): "they practice breathing in/out experiencing the whole body"—after "in" and "out" could be a short pause.
* MN 11 At the beginning of section two the introductory gong is ringing again for a short moment.
* Pronunciations issues ([updated on an on-going basis here](https://github.com/sc-voice/sc-voice/wiki/Mispronunciations))



#### Research

* English-speaking accessibility tester
* [German accessibility tester](https://discourse.suttacentral.net/t/german-sutta-test-listening-files/11412)
* Feedback from RNIB
