Release notes for published releases are https://github.com/sc-karl/sc-voice/releases

## v0.7.0 (pending)

* **Romanized Pali search**: Now you can type "jhana" and directly get Bhante Sujato's translations. When a search pattern consists entirely of [a-z] characters, it is expanded into a full regular expression with Pali characters. For example, if you enter "jhana", then SC-Voice will search for "jh(a|ā)(n|ṅ|ñ|ṇ)(a|ā)" anywhere in the sutta file, which includes Pali as well as English. Bhante Sujato translates _jhāna_ as _absorption_, and the search results will show _absorption_ in the English quote and _jhāna_ in the Pali quote (e.g., AN10.72). Similarly, entering "sariputta" will find "Sariputta" or "Sāriputta".
* **DN33 voice failure**: At two hours spoken by Amy, DN33 exceeded SC-Voice internal limits. DN33 is now downloadable for offline listening
* **Mispronunciations**: `ariyasaccan'ti, preoccupations, purifications, immeasurables, purities, staunchly, smith’s` (and about 350 more corrections)
* **Downloader alert**: Chrome download is silent for assisted users, so SC-Voice now has its own download alert that notifies user if download has completed or timed out after 60 seconds

## V0.8.0 (pending)

#### Auto-Sectioning

* Automatic sectioning: Suttas will be broken up into sections automatically. Section breaks are determined by text segment leading numbers as well as maximum number of segments in a section. Sectioning will help assisted users navigate long suttas such as DN33.
