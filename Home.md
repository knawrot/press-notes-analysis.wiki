Wiki służy dokumentacji projektu nr 15. "*Analiza danych w notkach prasowych związanych z Polską i jej sąsiadami*".

## Wprowadzenie
Celem projektu jest analiza danych w notatkach prasowych związanych z Polską i jej sąsiadami. Stworzony system ma analizawać notatki prasowe i oznaczać je tagami na podstawie wcześniej wybranych tematów.

## Dane źródłowe
Dostarczone nam dane źródłowe zawierają notki prasowe z różnych czasopism w różnych językach. Dane te zapisane są w formacie CSV. Pliki te występują w różnych wersjach dla każdego źródła, my zainteresowani jesteśmy tylko najszerszym wariantem *rss_unique_TAG_country*, który posiada kolumnę opisującą, jakiego kraju dotyczy dana notka. Jak się poniżej okazuje i to otagowanie nie jest nazbyt precyzyjne. 

Poczyniliśmy własne próby zgromadzenia statystyk odnośnie Polski państw sąsiadujących używających w wyszukiwaniu słów kluczowych takich jak nazwa państwa lub narodowość. Dzięki temu, przynajmniej statystycznie, uzyskaliśmy nieco lepsze rezultaty, które zapewne mogą być obarczone pewnym błędem pomiarowym (na przykład polish to nie tylko narodowość a także połysk). Ponadto, aktualnie rozważamy tylko notatki angielskojęzyczne. Nasze statystyki prezentują się następująco:

| Kraj | Wystąpienia z tagiem | Ogółem |
| ------------- |:-------------:| -----:|
| Polska | 1 296 | 2 508 |
| Niemcy | 5 970 | 13 991 |
| Czechy | 417 | 685 |
| Słowacja | 0 | 284 |
| Ukraina | 17 148 | 32 367 |
| Białoruś | 325 | 758 |
| Litwa | 133 | 366 |
| Rosja | 17 996 | 37 808 |
| --- | --- | 453 484 |