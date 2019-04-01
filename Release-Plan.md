This page documents planned features for [voice.suttacentral.net](https://voice/suttacentral.net).
See also historical [release notes](https://github.com/sc-karl/sc-voice/releases).

| Emoji | Meaning |
| :---: | :------ |
| :heavy_check_mark: | completed |
| :construction: | in progress |
| :exclamation: | drop-everything-else-highest-priority |
| :cry: | deferred  |
| :question: | not reproducible. Possibly already fixed by software or content change. |
| :grey_question: | needs to be confirmed/defined by developer |
| :cookie: | confirmed by developer as doable for the release


## V1.3.0 (April 2019)

#### Features

* :heavy_check_mark:  Developer Documentation sufficient for A-SC to launch Voice on their own computer.
* :heavy_check_mark: Write instructions for AWS EC2 setup.
* :heavy_check_mark: Document Cloud Storage strategy (see [here](https://github.com/sc-voice/sc-voice/wiki/Architecture:-Storage))
* :heavy_check_mark: Set up staging server, including documentation.
* :heavy_check_mark: Set up Voice on AWS in SSL mode
* :heavy_check_mark: Transition Voice operations to a different AWS account—Phase 1: Bring up Voice on an EC2 server having an Elastic IP in a different AWS Account.
* :heavy_check_mark: Increase EC2 disk space from 8 GB to 16 GB.
* :heavy_check_mark: Thread "[How do you use SC-Voice](https://discourse.suttacentral.net/t/how-do-you-use-suttacentral-voice/12384?u=sabbamitta)" on D&D, linked to About/Help page.


#### Bugs: Pronunciation corrections

* :heavy_check_mark: Aditi mispronounces the *e* in *eso* (not related to any particular sutta).
* :heavy_check_mark: DN 2 section 6 segment 12: Aditi mispronounces the *e* in *ekūnapaññāsa* (except on the first occurrence of the word she gets it right);
* :heavy_check_mark: MN 18 section 2 segment 31: Aditi mispronounces the first *e* in *esevanto*.
* :heavy_check_mark: MN44:2.6 Aditi: *bhikkhuniṃ* 
* :heavy_check_mark: MN44:2.6 Aditi: *uttariṃ*
* :heavy_check_mark: AN 4.192, Aditi: *manasikarotā* sounds like *mansikarotā*.
* :heavy_check_mark: MN 18 Adiit: *phassapaññattiyā*, omits the *a* following *ss*;
* :heavy_check_mark: MN 18 Aditi: *papañcasaññāsaṅkhā*, omits the *a* following *papañc* 
* :heavy_check_mark: MN 18 Aditi: *uṭṭhāyāsanā*, omits the *a* following the *s* 
* :heavy_check_mark: DN 2 section 6 segment 12: *satta* is mispronounced in various ways, sometimes omitting the first, sometimes the second *a*.
* :heavy_check_mark: Aditi: Space out long words by adding space between vowel and following consonant.
* :heavy_check_mark: MN35:2.1 Aditi mispronounces *bhassappavādako*, omits the *a* between *ss* and *pp*.
* :heavy_check_mark: MN 36, 28.2 and 28.3 *pasataṃ*—although not a long word, Aditi still swallows the second *a* and says *pastaṃ*.
* :heavy_check_mark: MN35:30.6 *dakkhiṇeyyaṃ* Aditi swallows the middle of the word.
* :heavy_check_mark: In AN 8.6, the two words _anurujjhati_ and _paṭivirujjhati_ occur in segments 27–30. Each time Aditi has trouble pronouncing the "_jj_" in _anurujjhati_ (sounds like "_dz_"), but does it well in _paṭivirujjhati_.
* :heavy_check_mark: AN8.6:6.3 and 6.4 In *nanurujjhati* the above bug is still reproducible.
* :heavy_check_mark: MN 10 section 2 segments 9 ff Pali "_abhijjhādomanassaṃ_": "_jj_" is pronounced as "_dz_".
* :heavy_check_mark: MN 10 section 16 all segments, Pali "_Dhammānupassanābojjhaṅgapabba_": in "_bojjhaṅga_" in all its grammatical forms, "_jj_" is pronounced as "_sj_" (some exceptions though where it sounds correct).
* :heavy_check_mark: AN 4.163 section 2 segment 24: Aditi mispronounces the *jh* in *jhānaṃ* (like "dzh").
* :heavy_check_mark: AN 8.6 section 2 segment 7: Aditi raises pitch at "viseso"; in segment 54 the word occurs again: here she doesn't raise pitch, but speaks a short "e" instead of a long.
* :heavy_check_mark: MN 11 section 2 segment 29: Aditi raises pitch at "viseso".
* :heavy_check_mark: SN 56.11 section 2 segment 17: Aditi raises pitch at "asesavirāganirodho".
* :heavy_check_mark: AN 7.1 section 1 segment 2, Pali: "_Dhanavagga_"—the "_h_" is not pronounced.
* :heavy_check_mark: AN 5.27 section 2 segments 1, 2, 9, and 10 Pali: the final *ṁ* in *Samādhiṃ* is pronounced like *m*.
* :heavy_check_mark: MN 15 section 2 segments 8 & 60 Pali: in *maṁ* the *ṁ* is pronounced as *m*.
* :heavy_check_mark: MN 11 section 2 segments 117, 119, 121: Aditi mispronounces *kiṃsamudayaṃ*.
* :heavy_check_mark: Aditi says *Sayutta Nikaya* instead of *Saṁyutta*.
* :heavy_check_mark: MN 36:10.5 Aditi mispronounces the *ṁ* in *kesamassuṃ*, says *kesamassun*.
* :heavy_check_mark: MN 15 section 2 in many segments between 163 and 249 occurs the word *tesaṃyeva*, and Adit omits the *ṁ* here. The same in *sabbasaṁyeva* in segments 252 & 257; MN35:14.4 *bhagavantaṃyeva*.
* :heavy_check_mark: AN 4.6 Aditi omits the *v* in *veyyākaraṇaṃ* (occurs multiple times).
* :heavy_check_mark: MN 10 section 7 segment 4 Pali: "_paccavekkheyya_" is mispronounced (the second *e* sounds strange).
* :heavy_check_mark: MN35:1.2 and MN35:2.2 Aditi mispronounces the *e* in *vesāliyaṃ*; MN35:5.4 *eḷakaṃ*; MN35:7.5 *Esa*; MN35:12.4 *pasenadissa*; MN35:24.5 *vesārajjappatto*
* :heavy_check_mark: MN 36, 17.11, 18.11 and 19.10 Adti mispronounces the *e* in *kāmesu*.
* :heavy_check_mark: MN35 The ending -iṁ is mispronounced: in 2.3 *saṅghiṃ*, *gaṇiṃ*; in 3.3: *saddhiṃ*; in 3.4: *assajiṃ*; in 5.10 *pokkharaṇiṃ*; in 7.5 *aññatarasmiṃ*; in 8.3 inside of words *nisīdiṃsu*, *sammodiṃsu*, and *tenañjaliṃ*; in 10.3 *vuddhiṃ*, *virūḷhiṃ*, *pathaviṃ*
* :heavy_check_mark: MN38:5.11; Aditi; "paṭisaṃvedetī" is pronounced as "paṭisavedetī".
* :heavy_check_mark: Aditi, AN4.57:1.2 "āsane": another swallowed "a" in a 5 letter word—so we might lower the limit for spacing again.
* :heavy_check_mark: MN38:14.1; Aditi; In this segment quite a few words are strangely pronounced.
  * The phrase "diṭṭhiṃ evaṃ parisuddhaṃ": in "evaṃ" the "ṃ" is pronounced like "m".
  * Same phrase: in "parisuddhaṃ" the word ends abruptly with the last "a".
  * "kelāyetha" sounds like "kalāyetha".
  * The same again in segment 14.3.

#### Bugs: Search
* :heavy_check_mark: "DA21" returns AN1.992-1151
* :heavy_check_mark: "Snp1.8" returns S​N​56.131
* :heavy_check_mark: "Kp9" finds DN34
* :heavy_check_mark: Search for *anathapindika* finds nothing.
* :heavy_check_mark: Results for "AN10.50-100" are wrong
* :heavy_check_mark: "Sagathavaggasamyutta" does not show SN11.25 in Section 1 title
* :heavy_check_mark: Sutta ID’s that include a space are not found.

#### Bugs: Other
* :heavy_check_mark: Quote icon doesn't work.
* :heavy_check_mark: The same code is returning different hashcodes on different machines.
* :heavy_check_mark: Search for "paticcasamuppa" finds nothing.
* :heavy_check_mark: Search results order: DN should be sorted.
* :heavy_check_mark: HTML code show in text panel 
	* The html list element is shown in the text panel of [AN4.200](http://50.18.90.151/scv/index.html?r=0.8001901490597741#/?showId=false&iVoice=2&showLang=2&search=an4.200%2Fen%2Fsujato&maxResults=25&ips=3&lang=en).
   * AN 4.163 section 2 segment 3 (list tags, EN)
   * AN 4.6:1.3
   * The same in SN 3.21 section 2 segment 5
   * SN 22.59 section 2 segment 45 (English)
   * DN28
   * MN22 SC27.1, 27.5
   * MN24 section 2 segment 128
   * MN35 various places
   * MN49.25.1
   * MN62.3.2
   * MN85.31.5
   * MN100.28.5
   * Mn102.4.5
   * MN109.13.2
* :heavy_check_mark: Combine kd texts in caches.
* :heavy_check_mark: Replace "sujato" by "mahasangiti" in the names of Pali caches:
    * an_pli_mahasangiti_aditi
    * sn_pli_mahasangiti_aditi
    * dn_pli_mahasangiti_aditi
    * mn_pli_mahasangiti_aditi
    * kn_pli_mahasangiti_aditi


## Backlog

The backlog documents items not committed to any release. Backlog items are prioritized in descending order within a category.

#### Features

##### Long-term maintenance

The goal of long-term maintenance of SCV is satisfied when SCV becomes independent of its originator, with others being able to grow, prune or change software and content as needed with reasonable effort.

* :rocket: can start/stop AWS SCV servers (P1)
* :rocket: Admins can designate the server used as [voice.suttacentral.net](http://voice.suttacentral.net/) (P1)
* :rocket: Developers have access to all AWS Console functions for voice.suttacentral.net (P1)
* :rocket: Developers can effectively edit all sc-voice repositories (P1)
* :rocket: Admins can handle funding of SCV (P2)
* :rocket: Determine costs of increasing disk storage from 4GB to 30GB (P2 @ 1d)
* :rocket: Translators and Editors have content privileges: edit language dictionaries, voice definitions and examples. (P2)
* :rocket: Transition Voice operations to a different AWS account
   * Planning: draft a brief plan for the transition process (who is responsible for what, when etc)
   * Phase 2: switch voice.suttacentral.net to new Elastic IP.
* :rocket: Move Voice to SC server
* :rocket: Two-factor authentication for all users (P3)

##### :rocket: Segmented Voice Recording

* :fireworks: Investigate using aeneas synchronization map for suttas recorded by Bhante Sujato (ENG)
* :fireworks: Investigate where to store aeneas synchronization maps (ENG)
* :fireworks: Investigate Michael's Wasabi account for Voice (ENG)
* :fireworks: Propose new UX design to allow Bhante Sujato as a voice setting for Pali or English (UXDL)
* :x: UI for selecting high or low fidelity (UXDL)
* [NOT WITHIN THE SCOPE OF VOICE] Creating movies for YouTube from Ven. Yodha’s Dhamma Doodles with the text of the Vinaya and the sound of the Vinaya all synchronized together

##### :rocket: Accessibility
[For Homepage](https://discourse.suttacentral.net/t/scv-development/12192/45?u=sabbamitta)

##### Internationalization
* :rocket: Isolate translatable user interface text into language modules. (3d)

##### Voice Modules
* :rocket: Incorporate S3 Cloud Storage API into cache software to simplify cloud integration. This will permit (P1.5 @ 1w)
* :rocket: P2 Redirect selected caches to a cloud storage service that supports AWS S3 Storage API. (P2 @ 2w)

##### Search
* :rocket: Add link to Google search for searches with no results.
* :rocket: Search synonyms. I.e., find "bodhisattva|bodhisatta" for "bodhisattva". Also: karma, dharma. Also: anapanassati / anapanasati / anapana.
* :rocket: Converting sutta references in search: ":" = "."; "Long" = "Long Discourses" = "DN"; "Middle" = "Middle Length Discourses" = "MN"; "Linked" = "Connected Discourses" = "SN"; "Numbered" = "Numerical Discourses" = "AN". Sutta names: Convert “SPACEsutta” to “SPACE*sutta”.
* :rocket: Add notifications of the sort: ["NOTE: Your search for “Connected Discourses 12:23” has been converted into a search for “SN12.23”, which is the SuttaCentral abbreviation."](https://discourse.suttacentral.net/t/scv-staging/11922/298?u=sabbamitta) and ["NOTE: The terms “bodhisattva” (Sanskrit) and “bodhisatta” (Pali) are treated as synonyms in SC-Voice search."](https://discourse.suttacentral.net/t/scv-staging/11922/303?u=sabbamitta)
* :rocket: Customizable search result filter by Nikaya.
* :rocket: Search for Nikaya abbreviation *only* should return Nikaya collapsing list.
* :rocket: Search history. 
* :rocket: Integrate SCV search as an SC search option
* :rocket: "Take a break" / "Long read" sutta filter.

##### User interface
* :rocket: Adjust UI to make other resources more prominent.
* :fireworks: Integrate Nikaya structure.

##### User support
* :fireworks: Update About/Help page.
* :fireworks: Update search Wiki page.

##### Other
* :rocket: Pre-cache sutta sounds (to be divided into several portions and stretched over several releases).
* :rocket: Add human voice reading by Sujato.
* :rocket: Pronounce translator names fully in downloads. (Add introductory section again; has disappeared after release of v1.0.0.)
* :rocket: Adding new Nikaya introductions.  
* :rocket: Offline SCV capability.
* :rocket: Mobile app. 
* :rocket: (TBD) Download search results for multiple suttas as a multiple MP3s split by section to meet specified time limit
* :rocket: Expand SN12.23
* :rocket: SHIFT-Space on Previous/Next move to previous/next sutta in search results; easy link to previous / next sutta according to Nikaya structure.
* :rocket: Adding segmented Vinaya to SCV (as available)
* :rocket: Paste in arbitrary Buddhist text for downloading MP3's.
* :rocket: How do I find/annotate a sutta I am currently studying? (https://discourse.suttacentral.net/t/provide-the-ability-to-mark-an-article-as-read/12268/9?u=sabbamitta)
* :rocket: Improve time indicator. ([more info](https://discourse.suttacentral.net/t/scv-development-v1-3/12312/270))


#### Bugs

* :rocket: Search results errors:
  * Search for 'MN 1-50' or 'MN 1-10' returns "No suttas found"; and [other problems](https://discourse.suttacentral.net/t/suttacentral-voice-v1-0-0-released/11844/341?u=sabbamitta).
  * Search for sutta range such as AN10.1-50 sometimes fails with sutta not found for "bodhi"
  * :construction: "majjhimanikaya1-50" (with or without capital) brings results, namely 50 times DN 34!
* :rocket: Display Thig/Thag sutta IDs in title case. 
* :rocket: The name Sabbamitta only occurs twice in the canon.
* :rocket: MN 11 At the beginning of section two the introductory gong is ringing again for a short moment (the same in other suttas).
* :rocket: Short default bell sound: Another sound is played first, and then the actual bell is only audible for a very short time (~ 1 sec).—Not always reproducible.
* :rocket: Pause button is not working sometimes—not reproducible.
* :rocket: UI design "SuttaCentral Voice" looking different on different OS / browsers.
* :rocket: Enable uppercase usernames.

#### Pronunciation corrections

##### Raveena
* :rocket: sn12.51:10.4-6 Raveena says "bedatched" instead of "detached".

##### Amy
* :rocket:  mn35:29.3 Amy says "It has time" instead of "It's time".
* :rocket: MN 10 section 4 segments 7 ff (similarly certainly in other suttas on breath meditation), English (Amy): "they practice breathing in/out experiencing the whole body": Amy slightly lowers pitch on the second syllable of *breathing*, then speaks *in experiencing* as belonging closely together, which gives the sentence quite a different meaning. Maybe add a short pause after "in" and "out"?
* :rocket: MN 17 section 2 segment 49: "*And the necessities of life that a renunciate requires—robes, alms-food, lodgings, and medicines and supplies for the sick—are hard to come by. ...*" Amy pronounces "dot—dot—dot" at the end of the segment.
   * The same in DN 34 section 10 segment 53 and other places in that sutta.
   * MN 17 #SC 23.3
   * MN 23 section 2 segments 65, 67, 69: "dot" is pronounced in the Pali.
   * MN 76 #SC 8.16
* :rocket: Amy: Pasenadi (similar to Jeta)
* :rocket: Amy mispronounces *Godhika* (for ex. in SN 4.23), *Anopama* (Thig 6.5), *Gosinga* (MN31, MN32), *Kosiya* (MN 37, 10.6), *Moggallāna* MN 37, 14.1—like Gotama.
* :rocket: MN 14 section 2 segments 114 and 118: Amy pronounces *Gotama* stressing the second syllable.
* :rocket: *desires*, Amy. While it may be a homograph, I can't think of any instance where it should be pronounced the way it is f.i. in AN 8.53.
* :rocket: MN 31 SC 5.8: Amy mispronounces *We're*.
* :rocket: Amy mispronounces "MN", for example in MN125:16.3; MN132:3.1.
* :rocket: AN 10.60:5.3 Amy mispronounces *The* in *"The eye and sights..."*.
* :rocket: MN36:3.6 Amy mispronounces *compassion*, says "compas-sion".
* :rocket: MN 36, 48.5 Amy says "bittness" instead of "bitterness".
* :rocket:  MN 36, 16.1: At the end of the Pali text the word "dot" is pronounced at the end of the Pali / beginning of the English section, by Amy.
* [Ones just for the record](https://github.com/sc-voice/sc-voice/wiki/Mispronunciations)

## Research

Once research items have matured sufficiently they/aspects of them will be converted into backlog items.

* :rocket: Own research with the use of screen readers
* :x: English-speaking accessibility tester
* [German accessibility tester](https://discourse.suttacentral.net/t/german-sutta-test-listening-files/11412)
* :x: Feedback from RNIB

#### Bhante Sujato's audio files
* :rocket: Research segmentation of Bhante Sujato's audio flac files.
* :rocket: Research OPUS generation from Bhante Sujato's audio flac files.
* :rocket: Research cloud storage for Bhante Sujato's audio flac files.
* :rocket: Research Wasabi S3 cloud storage
* TBD


