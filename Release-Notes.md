Release notes for published releases are https://github.com/sc-karl/sc-voice/releases

## V0.8.0 (pending)

####  Features
* Automatic sectioning: Suttas will be broken up into sections automatically. Section breaks are determined by text segment leading numbers as well as maximum number of segments in a section. Sectioning will help assisted users navigate long suttas such as DN33.
* [Sutta Player](https://github.com/sc-voice/sc-voice/wiki/Sutta-Player): audio player that recites sutta in both Pali and English, segment by segment with Previous, Play/Stop, and Next controls.

#### Bugs
* SC-Voice fails with `kamma Error: Maximum text length has been exceeded` when searching for _kamma_. Fixed by eliminating redundant SSML. Hopefully there won't be a longer Pali segment. This fix only reduces SSML by about 1/4, so it is possible that a longer Pali segment would also blow up.
