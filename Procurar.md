**A pesquisa por voz do SuttaCentral inclui apenas textos suportados.**

A instrução mais simples para usar a pesquisa é "basta digitar o que você deseja". Quando isso não for mais suficiente, este documento poderá ajudar.

### Compreendendo a pesquisa
A pesquisa por voz do SuttaCentral compreende diferentes estratégias de pesquisa, priorizadas da seguinte forma:

1. **Pesquisa por Sutta:** se você digitar o acrônimo do sutta, ele será retornado. Por exemplo, "mn1" retornará "MN 1".
1. **Pesquisa por frase:** se você digitar um texto que não seja um acrônimo para sutta, esse texto será usado para uma pesquisa de frase literal. Por exemplo, "azul, amarelo", "raiz do sofrimento".
1. **Pesquisa por palavra-chave:** se uma pesquisa literal não for bem-sucedida, o texto da pesquisa será dividido em "palavras", separadas por espaços. Suttas com TODAS as palavras serão mostrados. Por exemplo, não há suttas com as frases "amarelo azul" ou "qual é a raiz do sofrimento". O texto nesses exemplos não pode ser encontrado literalmente, mas há suttas que possuem "azul" e "amarelo". Existem também suttas contendo todas as palavras: "o que", "é", "a", "raiz", "de" e "sofrimento". Como as palavras encontradas podem estar em qualquer lugar do sutta, a pesquisa por palavra-chave geralmente retorna suttas não relacionados ao tópico de pesquisa desejado.

Como existem várias estratégias de pesquisa, o que você digita afeta os resultados da pesquisa. A pesquisa por sutta é mais rápida e a pesquisa por palavra-chave é a mais lenta (porque as outras duas estratégias de pesquisa foram tentadas e falharam). A pesquisa de frases é cirurgicamente precisa, enquanto a pesquisa de palavras-chave geralmente é útil na sua interpretação do que é relevante.

#### Pesquisa por Sutta
Os suttas são identificados exclusivamente pela combinação de _sutta_uid, idioma, tradutor_. Por exemplo, a seguir, são designações para diferentes documentos:

* `mn1/en/sujato` is the English translation of MN 1 by Bhikkhu Sujato
* `mn1/en/bodhi` is the English translation of MN 1 by Bhikku Bodhi

The above notation is a SuttaCentral convention that is convenient for its terseness. You can also use commonly accepted abbreviations with spaces and alternate capitalization:

* `MN 1/en/sujato`
* `MN 1/en/bodhi`
* `Sn 1.1/en/sujato`

The language and translator name can be omitted. The default language is English (i.e., 'en'). The default translator is inferred from the first Supported translation (see [[Support Policy]]). A Legacy translation is only returned if there is no Supported translation and may contain mispronunciations or misspellings. Lastly, language and translator are taken as preferences, and in case the combination entered will not lead to a result, alternates will be provided if found:

* `MN 1` is equivalent to `mn1/en/sujato` (Supported)
* `Sn1.1` is equivalent to `sn1.1/en/sujato` (Supported)
* `sn12.3/de/sujato` is equivalent to `sn12.3/de/geiger` (Alternate)


Sutta documents sometimes combine multiple short suttas into a single document. You can enter the specific sutta directly by number or use the entire range:

* `AN 1.1-10` returns the document having suttas AN 1.1 through AN 1.10
* `AN 1.2` also returns the document having suttas AN 1.1 through AN 1.10
* `an1.2` also returns the document having suttas AN 1.1 through AN 1.10

You can also enter a list of suttas for a playlist. When multiple suttas are returned, they are normally shown alphabetically. However, in this case, the suttas returned will be ordered as requested:

* `MN1, SN2.3, AN1.1`

#### Search for Pali text
When entering Pali text in the search box the diacritical marks don't matter for the search result. However the number and order of letters need to be correct.

#### Scoring relevance
Search results are prioritized in descending order by relevance score. Relevance is calculated based on:

* *M*: The more matches, the more relevance. This will be 1 or greater for a matching sutta.
* *F*: The fraction of matching translation segments. A short sutta with a few matches is more relevant than a larger suttas with the same number of matches. This number will always be less than 1.

The relevance score is simply **M+F**. For example, a 100 segment sutta with 2 matching segments would have a relevance score of: 

```
2 + 2/100 = 2 + 0.02 = 2.02
``` 

NOTE: Segments are the smallest units of text such as a single sentence, phrase or short paragraph structured according to semantic units in the root text (Pali).  (See [Segmentation Technology](https://github.com/sc-voice/sc-voice/wiki/Segmentation-Technology))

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
_Settings:Search results_

#### Sutta Playlists
![download link](https://github.com/sc-voice/sc-voice/blob/master/src/assets/play-all-de.png)

You can listen to the suttas listed in the search results. Just click "Play" directly under the result summary.

### FAQ
##### Why are my results different than SuttaCentral.net search?
SuttaCentral Voice search is different than SuttaCentral.net search. By design, SuttaCentral Voice search only shows suttas with topmost relevance score and will not show all the results shown by SuttaCentral.net search. Unlike SuttaCentral.net, SuttaCentral Voice search does not return results from outside the four main Nikayas of the Pali canon and the early parts of the Khuddaka Nikaya. (The Vinaya texts will be included as soon as they are available in segmented form.) Since visual scanning of search results is difficult or impossible for the assisted user, the design prioritizes simple utility over exhaustive results to avoid overwhelming the user.

##### Why can't I find the search term in one of my search results?
SuttaCentral Voice searches sutta text as well as annotational text (i.e., "blurbs") attached to the sutta. For example, searching for "study" returns SN55.53, which has "study" only in the editorial annotation.
