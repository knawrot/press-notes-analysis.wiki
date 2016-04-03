Wiki służy dokumentacji projektu nr 15. "*Analiza danych w notkach prasowych związanych z Polską i jej sąsiadami*".

## Wprowadzenie
Celem projektu jest analiza danych w notatkach prasowych związanych z Polską i jej sąsiadami. Stworzony system ma analizawać notatki prasowe i oznaczać je tagami na podstawie wcześniej wybranych tematów.

## Dane źródłowe
Dostarczone nam dane źródłowe zawierają notki prasowe z różnych czasopism w różnych językach. Dane te zapisane są w formacie CSV. Pliki te występują w różnych wersjach dla każdego źródła, my zainteresowani jesteśmy tylko najszerszym wariantem *rss_unique_TAG_country*, który posiada kolumnę opisującą, jakiego kraju dotyczy dana notka. Jak się poniżej okazuje i to otagowanie nie jest nazbyt precyzyjne. 

Poczyniliśmy własne próby zgromadzenia statystyk odnośnie Polski państw sąsiadujących używających w wyszukiwaniu słów kluczowych takich jak nazwa państwa lub narodowość. Dzięki temu, przynajmniej statystycznie, uzyskaliśmy nieco lepsze rezultaty, które zapewne mogą być obarczone pewnym błędem pomiarowym (na przykład polish to nie tylko narodowość a także połysk). Ponadto, aktualnie rozważamy tylko notatki angielskojęzyczne. Nasze statystyki prezentują się następująco:

| Kraj | Wystąpienia z tagiem | Ogółem |
| ------------- |:-------------:| -----:|
| Polska | 1 264 | 1 812 |
| Niemcy | 5 763 | 9 667 |
| Czechy | 393 | 510 |
| Słowacja | 0 | 154 |
| Ukraina | 16 273 | 20 468 |
| Białoruś | 321 | 532 |
| Litwa | 131 | 230 |
| Rosja | 17 185 | 23 605 |
| --- | --- | 347 373 |

Przykładowe zapytanie wykorzystane przy generowaniu naszych staystyk:
```sql
SELECT COUNT(*) 
FROM (
   SELECT DISTINCT text2 
   FROM `rss_notes` 
   WHERE tag_country='UKR' OR text2 like '%ukraine%' OR text2 like '%ukrainian%'
) AS a
```

Statystyki te, jak wspomniano, obarczone są niestety pewnym błędem, wynikającym z tego, iż dla każdego kraju, którego dana notatka dotyczy, jest ona powielona w pliku. Problem polega na tym, że teksty tych notatek czasami nie są identyczne, w związku z czym w dalszym ciągu wyżej wymieniony SQL jest na nie podatny. Przykład:
```
KRAKOW, Poland - Polish police said on Tuesday they had detained two British teenage 
boys at the site of the former Auschwitz death camp on suspicion of stealing 
artifacts that belonged to prisoners held there during World War Two. 
The two, both aged 17, WERE...

vs

KRAKOW, Poland - Polish police said on Tuesday they had detained two British teenage
boys at the site of the former Auschwitz death camp on suspicion of stealing 
artifacts that belonged to prisoners held there during World War Two. 
The two, both aged 17, ARE...
```