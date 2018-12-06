This page documents planned features for SuttaVoice Voice Assistant

NOTE: Release notes for published releases are https://github.com/sc-karl/sc-voice/releases

## V1.0.0 (Jan 2019)

#### Features
* Download search results for multiple suttas as a single MP3 for offline listening (Pali and/or translated). 
* Audio cache garbage collection to meet disk quota.
* Insert line brake between "Examples" and the dedication to give greater prominence/definition to both. 

#### Bugs
* :heavy_check_mark: (DEV) suppress HTTP header warning in express that was cluttering logs
* Pali pronunciation errors from Bhante Sujato's table
* Amy pronounces “Jeta” with a short “e”, but it should be a long one.
* Aditi MN 10, section 11, segment 3: is garbled 
* The html list element is shown in the text panel of [AN4.200](http://50.18.90.151/scv/index.html?r=0.8001901490597741#/?showId=false&iVoice=2&showLang=2&search=an4.200%2Fen%2Fsujato&maxResults=25&ips=3&lang=en).
* MN 12 section 2 segment 31: and 50-51 warbling, especially long segments (no <breaks>)
* (pending estimation/discussion) The "Example" feature and home button lose user settings.
* The name Sabbamitta only occurs twice in the canon.
* (pending discussion) thig5.8 should play, but doesn't (new segmented thig and thag are expected reasonably soon).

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

* English-speaking accessibility tester
* [German accessibility tester](https://discourse.suttacentral.net/t/german-sutta-test-listening-files/11412)
* Feedback from RNIB
