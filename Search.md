### Using search
The simplest instruction for using search is "just type what you want."
When that no longer suffices, this document may help.

### Understanding search
SuttaCentral Voice search comprises different search strategies prioritized as follows:

1. **Sutta Search:** if you enter the acronym for a sutta, it will be returned. E.g., `mn1`, `MN 1`
1. **Phrase Search:** if you enter text that that is not an acronym for a sutta, that text is used for a verbatim phrase search. E.g., `blue, yellow`, `root of suffering`
1. **Keyword Search:** if a verbatim search is unsuccesful, the search text will be broken up into "words" as separated by spaces. Suttas having ALL the words will be shown. E.g., 'blue yellow', `what is the root of suffering`

Since there are multiple search strategies, what you type affects your search results.
Sutta search is fastest and keyword search is the slowest 
(because the other two search strategies will have been tried and failed).
Phrase search is surgically precise while keyword search is generally helpful in its loose interpretation of what is relevant.

### Scoring relevance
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

The relevance score is computes as the number of matching segment language lines in a sutta.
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

### Regular expressions
Many people on SuttaCentral have been using `grep` for search. 
The `grep` program is very powerful and supports the ability to match 
[regular expressions](https://www.google.com/search?q=grep+-E+option). 
SuttaCentral Voice supports grep regular expressions (e.g., `root.*suffering`).
