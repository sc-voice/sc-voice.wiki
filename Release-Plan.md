This page documents planned features for SuttaVoice Voice Assistant

NOTE: Release notes for published releases are https://github.com/sc-karl/sc-voice/release

## V0.9.1 (Dec. 3-7, 2018)

#### Features
* :heavy_check_mark: Dedication on home page provides examples of searches
* :heavy_check_mark: "Examples" button provides 3 random search links
* :heavy_check_mark: "Play Sutta" button on each search result
* :heavy_check_mark: Show SuttaPlayer time estimate
* Auto-play sutta after launch sound.

#### Bugs
* :heavy_check_mark: Handle ṁ, ṃ, ṅ with the same phoneme
* :heavy_check_mark: [Another potential bug: *saṅkhāra" sounds like sakhāra—I can’t hear the ṅ at all.](https://github.com/sc-voice/sc-voice/commit/382bc237be791ff173c31247aa112f9a173b9cdf)
* :heavy_check_mark: Progress bar doesn't halt when playing search result quotes
* :heavy_check_mark: Untranslated segment causes playing to stop.
* :heavy_check_mark: Searching for "AN 5.179" returns " No suttas found", while "AN5.179" (no space) finds the sutta.
* :heavy_check_mark: In MN 12 section 2 segment 214 occurs the word naehibhaddantik

## V1.0.0 (Jan 2019)

#### Features
* Download search results for multiple suttas as a single MP3 for offline listening (Pali and/or translated). 
* Audio cache garbage collection to meet disk quota.

#### Bugs
* Pali pronunciation errors from Bhante Sujato's table
* Amy pronounces “Jeta” with a short “e”, but it should be a long one.
* The name Sabbamitta only occurs twice in the canon.
* Aditi MN 10, section 11, segment 3: is garbled 
* thig5.8 should play, but doesn't.
* The html list element is shown in the text panel of [AN4.200](http://50.18.90.151/scv/index.html?r=0.8001901490597741#/?showId=false&iVoice=2&showLang=2&search=an4.200%2Fen%2Fsujato&maxResults=25&ips=3&lang=en).
* MN 12 section 2 segment 31: and 50-51 warbling, especially long segments (no <breaks>)

## Backlog
The backlog documents items not committed to any release. Backlog items are prioritized in descending order within a category.

#### Features
* SHIFT-Space on Previous/Next move to previous/next sutta in search results.
* Option to auto-expand all details. Default is collapsed for the visually impaired.
* (TBC) Add blurb to spoken sutta.
* Search history. 
* Show white background instead of dark

#### Bugs
* In MN 11 section 2 from segment 109 on there occurs a few times the phrase Kiṃnidānā kiṃsamudayā kiṃjātikā kiṃpabhavā?. In segments 109, 115, and 117 Aditi doesn’t manage to properly pronounce the kiṃ in kiṃsamudayā.


#### Research

* [German tester](https://discourse.suttacentral.net/t/german-sutta-test-listening-files/11412)
