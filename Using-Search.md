SuttaCentral Voice Assistant search is different than SuttaCentral.net search. By design, SuttaCentral Voice Assistant search only shows immediately relevant results and will not show all the results shown by SuttaCentral.net search. Since visual scanning of search results is difficult or impossible for the assisted user, the design prioritizes simple utility over exhaustive results to avoid overwhelming the user.

### Searching for a known sutta
Suttas are uniquely identified by the combination of _sutta_uid, language, translator_. For example, following are designations for different documents:

* `mn1/en/sujato` is the English translation of MN 1 by Bhikkhu Sujato
* `mn1/en/bodhi` is the English translation of MN 1 by Bhikku Bodhi

The above notation is a SuttaCentral convention that is convenient for its terseness. You can also use commonly accepted abbreviations with spaces and alternate capitalization:

* `MN 1/en/sujato`
* `MN 1/en/bodhi`
* `Ds 1.1/en/sujato`

The language and translator name can be omitted. The default language is English (i.e., 'en'). The default translator is inferred from the first Supported translation (see [[Support Policy]]). A Legacy translation is only returned if there is no Supported translation and may contain mispronunciations or misspellings:

* `MN 1` is equivalent to `mn1/en/sujato` (Supported)
* `ds1.1` is equivalent to `ds1.1/en/sujato` (Supported)
* `Thag 2.1` is equivalent to `thag2.1/en/sujato` (Legacy)

Sutta documents sometimes combine multiple short suttas into a single document. You can enter the specific sutta directly by number or use the entire range:

* `AN 1.1-10` returns the document having suttas AN 1.1 through AN 1.10
* `AN 1.2` also returns the document having suttas AN 1.1 through AN 1.10
* `an1.2` also returns the document having suttas AN 1.1 through AN 1.10

### Keyword search
Keyword search is not yet implemented