### v0.2.6 [production release](http://50.18.90.151/scv)
* implemented [[URL Format]] to save application settings and state in URL
* rewrote scid to file mapping to fix inaccessible suttas (e.g., SN36.31)
* streamlined screen reader handling of HTTP errors
* added page footer with Settings icon for bottom of tab order 
* link to SuttaCentral.net for any content not found on SC-Voice (e.g., SNP1.8)
* MP3 download enabled on HTML audio widget (click on ellipsis button of audio control)
* HTML audio slider enabled. You can now position to any point in the audio stream

### v0.2.7 (in progress)
* Decreased concurrent AWS Polly requests from 20 to 10. Hopefully this will alleviate the "File too short" issue encountered when listening to an uncached sutta.