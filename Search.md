**SuttaCentral Voice search includes only translated texts; legacy texts are not being searched.**

The simplest instruction for using search is "just type what you want."
When that no longer suffices, this document may help.

### Understanding search
SuttaCentral Voice search comprises different search strategies prioritized as follows:

1. **Sutta Search:** if you enter the acronym for a sutta, it will be returned. E.g., `mn1`, `MN 1`
1. **Phrase Search:** if you enter text that is not an acronym for a sutta, that text is used for a verbatim phrase search. E.g., `blue, yellow`, `root of suffering`
1. **Keyword Search:** if a verbatim search is unsuccessful, the search text will be broken up into "words" as separated by spaces. Suttas having ALL the words will be shown. E.g., 'blue yellow', `what is the root of suffering`. The text in those examples cannot be found verbatim, but there can be found results containing both "blue" and "yellow", or containing "what", "is", "the", "root", "of", and "suffering".

Since there are multiple search strategies, what you type affects your search results.
Sutta search is fastest and keyword search is the slowest 
(because the other two search strategies will have been tried and failed).
Phrase search is surgically precise while keyword search is generally helpful in its loose interpretation of what is relevant.

#### Sutta Search
Suttas are uniquely identified by the combination of _sutta_uid, language, translator_. For example, following are designations for different documents:

* `mn1/en/sujato` is the English translation of MN 1 by Bhikkhu Sujato
* `mn1/en/bodhi` is the English translation of MN 1 by Bhikku Bodhi

The above notation is a SuttaCentral convention that is convenient for its terseness. You can also use commonly accepted abbreviations with spaces and alternate capitalization:

* `MN 1/en/sujato`
* `MN 1/en/bodhi`
* `Sn 1.1/en/sujato`

The language and translator name can be omitted. The default language is English (i.e., 'en'). The default translator is inferred from the first Supported translation (see [[Support Policy]]). A Legacy translation is only returned if there is no Supported translation and may contain mispronunciations or misspellings:

* `MN 1` is equivalent to `mn1/en/sujato` (Supported)
* `Sn1.1` is equivalent to `sn1.1/en/sujato` (Supported)

Sutta documents sometimes combine multiple short suttas into a single document. You can enter the specific sutta directly by number or use the entire range:

* `AN 1.1-10` returns the document having suttas AN 1.1 through AN 1.10
* `AN 1.2` also returns the document having suttas AN 1.1 through AN 1.10
* `an1.2` also returns the document having suttas AN 1.1 through AN 1.10

#### Search for Pali text
When entering Pali text in the search box the diacritical marks don't matter for the search result. However the number and order of letters need to be correct.

#### Scoring relevance
Search results are prioritized in descending order by relevance score.
Each search result shows its relevance score (e.g., `matches: 5 or 180`).
The first number (e.g., 5) is the relevance score.
The second number (e.g., 180) is the number of text segments in the sutta.

Text segments were introduced by Bhante Sujato in his translations
to formally encapsulate atomic units of meaning. Text segments can be short:

```
Why is that?
```

And text segments can be long:

```
But he doesn’t conceive extinguishment, 
he doesn’t conceive regarding extinguishment, 
he doesn’t conceive as extinguishment, 
he doesn’t conceive that ‘extinguishment is mine’, 
he doesn’t take pleasure in extinguishment.
```

Segments are multi-lingual in design and bi-lingual in practice.
This means that each segment typically has two _segment language lines_:

```
    en: He directly knows extinguishment as extinguishment.
    pli: Nandī dukkhassa mūlan’ti—
```

The relevance score is computed as the number of matching segment language lines in a sutta.
For example, when searching for "extinguishment", 
the following segment only adds 1 to the relevance
score even though "extinguishment" occurs twice:

```
He directly knows extinguishment as extinguishment.
```

Note that the relevance score will double for segments with bi-lingual matches.
For example, searching for "Sāriputta" yields high relevance scores since "Sāriputta"
occurs in both English and Pali segment language lines:

> MN 12 The Longer Discourse on the Lion’s Roar **matches: 174 of 356**

#### Regular expressions
Many people on SuttaCentral have been using `grep` for search. 
The `grep` program is very powerful and supports the ability to match 
[regular expressions](https://www.google.com/search?q=grep+-E+option). 
SuttaCentral Voice supports grep regular expressions (e.g., `root.*suffering`).

#### Alternate spellings
Keyword searches are normally restrictive in that all keywords must be present 
for a sutta to qualify as a search result.
Sometimes however, one needs to search for all alternate spellings.
For example, the search for "bodhisattva" and the search for "bodhisatta" both
return results, but the search for "bodhisattva bodhisatta" returns nothing because
no sutta uses both spellings.

To search for all alternate spellings, use the vertical bar "|" to separate
alternates. For example, searching for "bodhisattva|bodhisatta" returns
all suttas with either spelling.

#### Number of Search Results 
The number of search results is constrained initially to 5. Limiting search results gives you something useful quickly. 
If you need more search results, just change the maximum in 
_Settings:Search settings_

#### Sutta Playlists
<a href="https://raw.githubusercontent.com/sc-voice/sc-voice/master/public/img/playall.png"><img
    src="https://raw.githubusercontent.com/sc-voice/sc-voice/master/public/img/playall.png" height="200px"/></a>

You can listen to the suttas listed in the search results. Just click "Play" directly under the result summary.

### FAQ
##### Why are my results different than SuttaCentral.net search?
SuttaCentral Voice Assistant search is different than SuttaCentral.net search. By design, SuttaCentral Voice Assistant search only shows immediately relevant results and will not show all the results shown by SuttaCentral.net search. Since visual scanning of search results is difficult or impossible for the assisted user, the design prioritizes simple utility over exhaustive results to avoid overwhelming the user.

##### Why can't I find the search term in one of my search results?
SuttaCentral Voice Assistant searches sutta text as well as annotational text (i.e., "blurbs") attached to the sutta. For example, searching for "study" returns SN55.53, which has "study" only in the editorial annotation.
