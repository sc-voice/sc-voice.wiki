This page documents planned features for SuttaVoice Voice Assistant

NOTE: Release notes for published releases are https://github.com/sc-karl/sc-voice/releases

#### Legend
* :heavy_check_mark: completed
* :construction: in progress
* :exclamation: drop-everything-else-highest-priority

## V1.1.0 (25 Jan 2019)

#### Features

* :exclamation: add SSL
* Update SCV to include Bhante Sujato's Thig/Thag translations

#### Bugs

* Request latency (fixing delay between reading of segments)
* Sutta IDs are not displayed on search results page when a word search is entered 
* Sutta IDs display in lower case on search results page when a sutta section is search for by ID (eg. "sn17")
* :heavy_check_mark: Cookies should expire in 10 years


## V1.1.1 (early/mid Feb 2019) - TBD

#### Features

* Russell reads current SC intro pages as per suttacentral.net/introduction
* Update segmented texts.
* Automate refresh of updated content on SCV server(s)
* Automate content update of sc-voices/suttas
* Search box at previous width on lager screens (pending solution).
* Search synonyms. I.e., find "bodhisattva|bodhisatta" for "bodhisattva". Also: karma, dharma
* Add translated sutta titles to search results
* Add link to Google search for searches with no results.
* Pronounce translator names fully in downloads.

#### Bugs


* HTML code show in text panel 
	* The html list element is shown in the text panel of [AN4.200](http://50.18.90.151/scv/index.html?r=0.8001901490597741#/?showId=false&iVoice=2&showLang=2&search=an4.200%2Fen%2Fsujato&maxResults=25&ips=3&lang=en). The same in SN 3.21 section 2 segment 5.
	* SN 22.59 section 2 segment 45, English “So you should truly see any kind of form at all—past, future, or present; internal or external; coarse or fine; inferior or superior; far or near: <em>all</em> form—with right understanding: ‘This is not mine, I am not this, this is not my self.’”—the html code is visible in the text.  I’ve double checked on the main site, and there it’s not—but this may be one of the rare instances that indeed there is a word emphasized with italics in the text!  The same occurs again in segment 49.
* MN 12 section 2 segment 31: and 50-51 warbling, especially long segments (no <breaks>)
* The name Sabbamitta only occurs twice in the canon.
* Search for DA21 returns AN1.992-1151
* Search for Sagathavaggasamyutta does not show SN11.25 in Section 1 title

#### Pronunciation corrections

* Raveena: keeping what they’ve learned. (says "earned")
* Amy pronounces "Buddha" in an Americanized way. 
* Adjust Amy's pronunciation of _Gotamī_ and _Kosala_ (like Gotama).


## V1.2.0 (Feb/Mar 2019) - TBD
* Include explanatory, introductory and other "non-sutta" content:
  * Explaining SCV & SC
  * Adding new Nikaya introductions (as available). 
  * Add blurb material.

## Backlog

The backlog documents items not committed to any release. Backlog items are prioritized in descending order within a category.

#### Features
* Offline SCV capability.
* Mobile app. 
* (TBD) Download search results for multiple suttas as a multiple MP3s split by section to meet specified time limit
* Expand SN12.23
* SHIFT-Space on Previous/Next move to previous/next sutta in search results.
* Search history. 
* "Take a break" / "Long read" sutta filter. 
* Show white background instead of dark
* Adding segmented Vinaya to SCV (as available)
* Paste in arbitrary Buddhist text for downloading MP3's.


#### Bugs
* MN 11 At the beginning of section two the introductory gong is ringing again for a short moment (the same in other suttas).

#### Pronunciation corrections

* [Temporarily suspended, except for English homographs] Pronunciations issues ([updated on an on-going basis here](https://github.com/sc-voice/sc-voice/wiki/Mispronunciations))
* MN 10 section 4 segments 7 ff (similarly certainly in other suttas on breath meditation), English (Amy): "they practice breathing in/out experiencing the whole body": Amy slightly lowers pitch on the second syllable of *breathing*, then speaks *in experiencing* as belonging closely together, which gives the sentence quite a different meaning. Maybe add a short pause after "in" and "out"?
* MN 17 section 2 segment 49: *And the necessities of life that a renunciate requires—robes, alms-food, lodgings, and medicines and supplies for the sick—are hard to come by. ...* Amy pronounces "dot—dot—dot" at the end of the segment.
* :white_check_mark: DN 2 section 6 segment 12: Aditi speaks the whole segment as one word - hardly understandable (long segment, "AI in pain"); similar in section 35 segments 3 & 6 (not quite as bad).
* :white_check_mark: MN 10 section 11 segment 3, Pali: varying pitch, no breaks between words, doesn't pronounce all letters, reads "opening parentheses" and "closing parentheses" (long segment).
* DN 2 section 6 segment 12: Aditi mispronounces the *e* in *ekūnapaññāsa* (except on the first occurrence of the word she gets it right); same segment: *satta* is mispronounced in various ways, sometimes omitting the first, sometimes the second *a*.
* MN 11 section 2 segments 117, 119, 121: Aditi mispronounces *kiṃsamudayaṃ*.
* AN 8.6 section 2 segment 7: Aditi raises pitch at "viseso"; in segment 54 the word occurs again: here she doesn't raise pitch, but speaks a short "e" instead of a long.
* MN 11 section 2 segment 29: Aditi raises pitch at "viseso".
* SN 56.11 section 2 segment 17: Aditi raises pitch at "asesavirāganirodho".
* Amy: Pasenadi (similar to Jeta)
* MN 14 section 2 segments 114 and 118: Amy pronounces *Gotama* stressing the second syllable.

* AN 8.6 section 2 segment 61: "_mathenti_" Aditi pronounces a long e, but it should be short (the syllable still becomes long because it ends in a consonant). 
* AN 7.1 section 1 segment 2, Pali: "_Dhanavagga_"—the "_h_" is not pronounced.
* In AN 8.6, the two words _anurujjhati_ and _paṭivirujjhati_ occur in several segments. Each time Aditi has trouble pronouncing the "_jj_" in _anurujjhati_ (sounds like "_dz_"), but does it well in _paṭivirujjhati_.
* MN 10 section 2 segments 9 ff Pali "_abhijjhādomanassaṃ_": "_jj_" is pronounced as "_dz_".
* MN 10 section 7 segment 4 Pali: "_paccavekkheyya_" is mispronounced.
* MN 10 section 16 all segments, Pali "_Dhammānupassanābojjhaṅgapabba_": in "_bojjhaṅga_" in all its grammatical forms, "_jj_" is pronounced as "_sj_" (some exceptions though where it sounds correct).
* AN 5.27 section 2 segments 1, 2, 9, and 10 Pali: the *ṁ* in *Samādhiṃ* is pronounced like *m*.
* MN 15 section 2 segments 8 & 60 Pali: in *maṁ* the *ṁ* is pronounced as *m*.
* MN 15 section 2 (Pali) in many segments between 163 and 249 occurs the word *tesaṃyeva*, and Adit omits the *ṁ* here. The same in *sabbasaṁyeva* in segments 252 & 257.
* :white_check_mark: AN 7.1 section 1 segment 3: Amy pronounces "1st" as "ist".

## Research

Once research items have matured sufficiently they/aspects of them will be converted into backlog items.

* English-speaking accessibility tester
* [German accessibility tester](https://discourse.suttacentral.net/t/german-sutta-test-listening-files/11412)
* Feedback from RNIB


