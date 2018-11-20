Release notes for published releases are https://github.com/sc-karl/sc-voice/releases

## V0.9.0 (pending)

####  Features
* Play search results.
* Search results now have a separate link to sutta. This makes it easy to copy/cut text from the translated quote shown in the search.
* Faster search. Search result audio is now on-demand vs. pre-computed.
* Faster playback. Sutta Player audio is now on-demand vs. pre-computed.
* Content display. Show Pali and/or translated text option in settings.
* [Aditi voice](https://github.com/sc-voice/sc-voice/wiki/Voices) is now used for Pali audio. Aditi has full set of [Hindi phonemes](https://docs.aws.amazon.com/polly/latest/dg/ph-table-hindi.html). Aditi's cadence is imprecise, with long vowels not being exactly twice as long as short vowels. Consult a human for chanting cadence.
* [Russell voice](https://github.com/sc-voice/sc-voice/wiki/Voices) is now available as a voice option for recitation. Russell should be intelligible for persons with high-frequency hearing loss. Russell is intermediate in speed between Amy and Raveena.
* Chapter subrange search (e.g., SN22.1-23)
* Sutta list search (e.g., SN22.1-23, MN44)
* Chapter search (e.g., SN22) returns all suttas in a chapter
* Added link to Bhikkhu Jiv's AN10 recordings to sc-voice wiki
* Sutta Player launch sound option.

#### Limitations
* Aditi will not speak numbers (e.g., 42) in Pali (since the numbers will be spoken in translation). Aditi will speak numbers written out in Pali (e.g., Tayo)

#### Bugs
* Search could not find "samditthi". Because I forgot to add ṭ to Pali pattern.
* SuttaPlayer stops playing for untranslated segments.
* SuttaPlayer cannot be paused when playing with Translated text only.

## V1.0.0 (pending)

#### Features
* Download search results for multiple suttas as a single MP3 for offline listening (Pali and/or translated). 
* Audio cache garbage collection to meet disk quota.
