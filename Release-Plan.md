This page documents planned features for [voice.suttacentral.net](https://voice/suttacentral.net).
See also historical [release notes](https://github.com/sc-karl/sc-voice/releases).

| Emoji | Meaning |
| :---: | :------ |
| :heavy_check_mark: | completed |
| :construction: | in progress |
| :exclamation: | drop-everything-else-highest-priority |
| :cry: | deferred  |
| :question: | not reproducible. Possibly already fixed by software or content change. |


## V1.1.2 (31 Jan 2019)

#### Features

* :heavy_check_mark: Update SCV to include Bhante Sujato's Thig/Thag translations (requires staging content in production)
* :heavy_check_mark: Mid-range Singing Bell by Coemgenu

#### Bugs

* :heavy_check_mark: https://voice.suttacentral.net should redirect to https://voice.suttacentral.net/scv (Thanks, Blake!)
* :heavy_check_mark: Pali/Translation speech settings are ignored for search result quotes

#### Pronunciation corrections

* :cry: Raveena: keeping what they’ve learned. (says "earned") *This is an [AWS bug](https://forums.aws.amazon.com/thread.jspa?threadID=297531) with no current resolution*
* :heavy_check_mark: Adjust Amy's pronunciation of _Gotamī_ and _Kosala_ (like Gotama).
* :heavy_check_mark: DN14 large numbers mispronounced. Search for "and one of". Amy.
* :heavy_check_mark: DN17:2.5.13 Reading error for 8,400,000,000
* :heavy_check_mark: DN18 2,400,000 not reading correctly
* :heavy_check_mark: DN18 it appears “Vessavaṇa” read incorrectly.
* :heavy_check_mark: DN 20.8.1 Amy says "Vettamittā" instead of “Vessamittā”.


## V1.2.0 (mid/late Feb 2019) - TBD

#### Features

* Request latency (fixing delay between reading of segments)
* Automate refresh of updated content on SCV server(s)
* Automate content update of sc-voices/suttas
* Adjust UI to make other resources more prominent. 
* Search box at previous width on lager screens (pending solution).
* Add translated sutta titles to search results
* Pronounce translator names fully in downloads. (Add introductory section again; has disappeared after release of v1.0.0.)

----

* Search synonyms. I.e., find "bodhisattva|bodhisatta" for "bodhisattva". Also: karma, dharma. Also: anapanassati / anapanasati / anapana.

#### Bugs

* HTML code show in text panel 
	* The html list element is shown in the text panel of [AN4.200](http://50.18.90.151/scv/index.html?r=0.8001901490597741#/?showId=false&iVoice=2&showLang=2&search=an4.200%2Fen%2Fsujato&maxResults=25&ips=3&lang=en). The same in SN 3.21 section 2 segment 5. AN 4.163 section 2 segment 3 (list tags, EN). DN 28.
	* SN 22.59 section 2 segment 45 (English).
    * DN28
* The name Sabbamitta only occurs twice in the canon.
* Search for DA21 returns AN1.992-1151
* Search for Sagathavaggasamyutta does not show SN11.25 in Section 1 title
* Search for paticcasamuppa finds nothing; so does search for *anathapindika*.
* Search results for DN should be sorted
* Search results for AN10.1-50 and AN10.50-100 are wrong

#### Pronunciation corrections

* MN 10 section 4 segments 7 ff (similarly certainly in other suttas on breath meditation), English (Amy): "they practice breathing in/out experiencing the whole body": Amy slightly lowers pitch on the second syllable of *breathing*, then speaks *in experiencing* as belonging closely together, which gives the sentence quite a different meaning. Maybe add a short pause after "in" and "out"?
* MN 17 section 2 segment 49: "*And the necessities of life that a renunciate requires—robes, alms-food, lodgings, and medicines and supplies for the sick—are hard to come by. ...*" Amy pronounces "dot—dot—dot" at the end of the segment.
* Amy: Pasenadi (similar to Jeta)



## Backlog

The backlog documents items not committed to any release. Backlog items are prioritized in descending order within a category.

#### Features
* Adding new Nikaya introductions. 
* Update About/Help page. 
* Add link to Google search for searches with no results.
* Offline SCV capability.
* Mobile app. 
* (TBD) Download search results for multiple suttas as a multiple MP3s split by section to meet specified time limit
* Expand SN12.23
* SHIFT-Space on Previous/Next move to previous/next sutta in search results.
* Search history. 
* "Take a break" / "Long read" sutta filter. 
* Adding segmented Vinaya to SCV (as available)
* Paste in arbitrary Buddhist text for downloading MP3's.


#### Bugs
* MN 11 At the beginning of section two the introductory gong is ringing again for a short moment (the same in other suttas).

#### Pronunciation corrections

* *desires*, Amy. While it may be a homograph, I can't think of any instance where it should be pronounced the way it is f.i. in AN 8.53.
* Aditi mispronounces the *e* in *eso* (not related to any particular sutta).
* DN 2 section 6 segment 12: Aditi mispronounces the *e* in *ekūnapaññāsa* (except on the first occurrence of the word she gets it right); same segment: *satta* is mispronounced in various ways, sometimes omitting the first, sometimes the second *a*.
* MN 18 section 2 segment 31: Aditi mispronounces the first *e* in *esevanto*.
* MN 18: *phassapaññattiyā* occurs repeatedly in that sutta, and Aditi omits the *a* following *ss*; the same for *papañcasaññāsaṅkhā*, the *a* following *papañc*; *uṭṭhāyāsanā*, the *a* following the *s*.
* AN 4.192, Aditi: *manasikarotā* sounds like *mansikarotā*.
* AN 8.6 section 2 segment 7: Aditi raises pitch at "viseso"; in segment 54 the word occurs again: here she doesn't raise pitch, but speaks a short "e" instead of a long.
* MN 11 section 2 segment 29: Aditi raises pitch at "viseso".
* SN 56.11 section 2 segment 17: Aditi raises pitch at "asesavirāganirodho".
* MN 14 section 2 segments 114 and 118: Amy pronounces *Gotama* stressing the second syllable.
* AN 7.1 section 1 segment 2, Pali: "_Dhanavagga_"—the "_h_" is not pronounced.
* AN 8.6 section 2 segment 61: "_mathenti_" Aditi pronounces a long e, but it should be short (the syllable still becomes long because it ends in a consonant).
* In AN 8.6, the two words _anurujjhati_ and _paṭivirujjhati_ occur in several segments. Each time Aditi has trouble pronouncing the "_jj_" in _anurujjhati_ (sounds like "_dz_"), but does it well in _paṭivirujjhati_.
* MN 10 section 2 segments 9 ff Pali "_abhijjhādomanassaṃ_": "_jj_" is pronounced as "_dz_".
* MN 10 section 16 all segments, Pali "_Dhammānupassanābojjhaṅgapabba_": in "_bojjhaṅga_" in all its grammatical forms, "_jj_" is pronounced as "_sj_" (some exceptions though where it sounds correct).
* AN 4.163 section 2 segment 24: Aditi mispronounces the *jh* in *jhānaṃ* (like "dzh").
* MN 10 section 7 segment 4 Pali: "_paccavekkheyya_" is mispronounced.
* AN 5.27 section 2 segments 1, 2, 9, and 10 Pali: the *ṁ* in *Samādhiṃ* is pronounced like *m*.
* MN 15 section 2 segments 8 & 60 Pali: in *maṁ* the *ṁ* is pronounced as *m*.
* MN 11 section 2 segments 117, 119, 121: Aditi mispronounces *kiṃsamudayaṃ*.
* MN 15 section 2 in many segments between 163 and 249 occurs the word *tesaṃyeva*, and Adit omits the *ṁ* here. The same in *sabbasaṁyeva* in segments 252 & 257.
* Amy mispronounces *Godhika* (for ex. in SN 4.23) and *Anopama* (Thig 6.5)—like Gotama.

## Research

Once research items have matured sufficiently they/aspects of them will be converted into backlog items.

* English-speaking accessibility tester
* [German accessibility tester](https://discourse.suttacentral.net/t/german-sutta-test-listening-files/11412)
* Feedback from RNIB


