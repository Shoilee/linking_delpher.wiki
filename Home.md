Welcome to the linking_delpher wiki!

## Project Description

This project investigates **how historical events can be linked to the people involved in them, and how those people and their relationships are represented within newspaper articles**. It aims to identify the relevant persons mentioned in connection with a given historical event and to analyze the network of relationships, roles, and references through which they are described in the text.

For example, given the historical event `tweede expeditie naar nias`, we retrieved `204` articles. We then applied NER to each article to identify person entities, which yielded an average number of [TODO: ...] person mentions per article. To reduce irrelevant results, we retained only those persons who were mentioned in the same sentence as the geographic location Nias, or in the sentence immediately before or after it. Using this filtering step, we identified [TODO: ...] person-name mentions in total. We then performed person disambiguation to merge mentions referring to the same individual, resulting in a smaller set of unique persons. The resulting person network visualization is shown below, where we can observe how individuals are connected within the historical context.

![vis.png](vis.png)


|Steps| Name | Input | output |  Method | Inspection Module| Visual Available? | ToDos| Improvement needed
|---| --- | ---| ---| ---| ---| ---| ---| ---|
|Step-1| Retrieve Article | Historial Event Title and time-period | Relevant articles from the Delpher newspaper dataset | SRU query using the event title and matching words, filtered to articles published within 10 years after the event start date | User can delete irrelevant articles (multipage_app/show_article.py)| YES | | We also have event descriptions (elasticsearch) 
|Step-2| Apply NER | OCRed article text | Annotations for person, place, organization, and historical events| GliNER with labels persoonsnaam, organisatie, locatie (geografisch), historisch_event | User can delete and add new annotation per article (src/inspect_ner.ipynb)| YES| | We can play around with the annotation labels or with different models
|Step-3| Person disambiguation | Extracted person-name entities | Identified mentions of the same person (assign URI) | Sentence embeddings with GysBERT on name strings | User can add or delete links in between node (src/similar_person_vis.py)| YES| | More context could improve disambiguation; Currently, script uses string-level matching only

The final network of people and article is going to visualised through src/person-article_vis.py .


Challenge: To compare different variants of these steps, we need ground truth data. One possible workflow is:

1. Apply the current methods to the data.
2. Build a UI to inspect and correct the outputs.
3. Use the corrected results to create ground truth.

This would also help us determine which (type of) algorithms or models are best suited to our data by understanding the shortcoming.

*Average reader can ignore the following section*

## Data Structure

- SRC is basically the list of events; must be addressable from your framework.

- SRC_meta is the enriched and parsed SRC, so that we can have enriched properties; we also store this in NoSQL.



> Why NoSQL? 
>
> since we do not have a uniform idea what kind of fields we will attach, we want max flexibiliry per record and iteration, so our db-schema does not hold us back from adding new fields on the fly.

```
  SRC_meta (event) has entries from ENT
Example:
  http://framework/src/1 (Just the event)
  http://framework/src_meta/1 (Event + seperated in properties, enrichment (e.g. links to ENT) on the fly, or prefered stored).
```

- DST is the list of newspapers articles that are within your target SRU-query (all of them).
- DST_meta is the enriched and parsed DST (newspaper articles) same as before with parsed an distinct properties, and like before stored in NOSQL backend. 

>Make this lazy loading, when you first requests dst_meta/1 it has to fetch the initial data from ds.
>
> do the processings / ner / date_formatting ect., store results and display, next time just show stored result.

```
Example:
  DST_meta (newspaper_article) has enries from ENT
  http://framework/dst/1 (Just a newspaper, fulltext)
  http://framework/dst_meta/1 (Nespapers sperated in properties, enrichment (e.g. links to ENT) on the fly, or prefered stored).
  http://framework/dst_meta/1/fulltext (Nespapers sperated in properties, enrichment (e.g. links to ENT) on the fly, or prefered stored).
  http://framework/dst_meta/1/entities_raw (Nespapers sperated in properties, enrichment (e.g. links to ENT) on the fly, or prefered stored).
  http://framework/dst_meta/1/entities_linked (Nespapers sperated in properties, enrichment (e.g. links to ENT) on the fly, or prefered stored).
```

- ENT is a copy of wikidata entities, so we can reference to this from both sides
> full dump of .nl avail, also handy if we can address this from our own framework.

- ENT_meta is where we have the parsed per record info.


----
At this point we can make a disambigous search index.

## Implementation

1.  We start just indexing all src_meta and dst_meta in seperate indexes (Solr or Elasticserch),
   as well as ENT itself.

> And the final stage the disambig software can now traverse each event in de db, and use the indexes to make matches or at least come up with a nice candidate list.


----
```
SRC_meta -> Events / parsed,
            and addressable and enriched (if needed).

            1 / Example:
                full_text: "Op 30 januari 1940 werd de zesde Elfstedentocht verreden.  Afgelastingen Oorspronkelijk zou de zesde Elfstedentocht op 21 december 1939 verreden worden. Het ijs was goed, en het leek er ook niet op dat het snel ging dooien. De sneeuwval was echter zo hevig dat de tocht verschillende keren moest worden uitgesteld. Een plan om werklozen als werkverschaffing te laten schoonmaken kreeg weinig weerklank in Den Haag. Toen men eindelijk dankzij een donatie van Koningin Wilhelmina het tweehonderd kilometer lange traject sneeuwvrij gemaakt had, zette de dooi plotseling in. Toen in het nieuwe jaar de vorst opnieuw inzette, werd de organisatie voor de tocht alweer snel op touw gezet. Op 15 januari zouden de Elfstedenschaatsers van start gaan, ware het niet dat de dooi opnieuw roet in het eten gooide. Uiteindelijk kon de Tocht der Tochten op 30 januari toch doorgaan."
                title: "Zesde Elfstedentocht"
                date_m: 01
                date_y: 1939
                date_d: 21
                UTC_DATE: 1939-01-21:00:00:00Z
                entities: set(Q150747, Q???) 
```
DST is just a huge Python3 set (A single list) with all identifiers that are potential targets.
```
DST -> Papers / 1 / [ MMUTRA04:253396087:mpeg21:a00029 , kdsaksad, dsasad] [0,1]


                full_text: "<text> <title>Er is nog niet veel leven in de scheepvaart</title> <p> Doch het begint langzaam te komen Waal, Oude Maas en Dordtsche Kil worden opengebroken Waterweg Rotterdam en Amsterdam is open </p> <p> 
                <dc:date>1938/12/25 00:00:00</dc:date>
                    <dc:identifier>
                    http://resolver.kb.nl/resolve?urn=ddd:110579079:mpeg21:a0211:ocr
                </dc:identifier>
                <dc:publisher>Dagblad De Telegraaf</dc:publisher>
                <dc:source>KB C 98</dc:source>
                <dc:title>
                REEDS 600 DEELNEMERS VOOR DEN ELFSTEDENTOCHT. Friesland valt van de eene verbazing in de andere.
                </dc:title>
                <dc:type>artikel</dc:type>
                <dcx:DelpherPublicationDate>Wed Nov 20 01:00:00 CET 2013</dcx:DelpherPublicationDate>
                <dcx:issued>1893</dcx:issued>  
```

```
SRC_meta -> Events / parsed,
            and addressable and enriched (if needed).

            1 / Example:
                full_text: "Op 30 januari 1940 werd de zesde Elfstedentocht verreden.  Afgelastingen Oorspronkelijk zou de zesde Elfstedentocht op 21 december 1939 verreden worden. Het ijs was goed, en het leek er ook niet op dat het snel ging dooien. De sneeuwval was echter zo hevig dat de tocht verschillende keren moest worden uitgesteld. Een plan om werklozen als werkverschaffing te laten schoonmaken kreeg weinig weerklank in Den Haag. Toen men eindelijk dankzij een donatie van Koningin Wilhelmina het tweehonderd kilometer lange traject sneeuwvrij gemaakt had, zette de dooi plotseling in. Toen in het nieuwe jaar de vorst opnieuw inzette, werd de organisatie voor de tocht alweer snel op touw gezet. Op 15 januari zouden de Elfstedenschaatsers van start gaan, ware het niet dat de dooi opnieuw roet in het eten gooide. Uiteindelijk kon de Tocht der Tochten op 30 januari toch doorgaan."
                title: "Zesde Elfstedentocht"
                date_m: 01
                date_y: 1939
                date_d: 21
                UTC_DATE: 1939-01-21:00:00:00Z
                entities: set(Q150747, Q???) 

```
DST is just a huge Python3 set (A single list) with all identifiers that are potential targets.

```
DST -> Papers / 1 / [ MMUTRA04:253396087:mpeg21:a00029 , kdsaksad, dsasad] [0,1]


                full_text: "<text> <title>Er is nog niet veel leven in de scheepvaart</title> <p> Doch het begint langzaam te komen Waal, Oude Maas en Dordtsche Kil worden opengebroken Waterweg Rotterdam en Amsterdam is open </p> <p> 
                <dc:date>1938/12/25 00:00:00</dc:date>
                    <dc:identifier>
                    http://resolver.kb.nl/resolve?urn=ddd:110579079:mpeg21:a0211:ocr
                </dc:identifier>
                <dc:publisher>Dagblad De Telegraaf</dc:publisher>
                <dc:source>KB C 98</dc:source>
                <dc:title>
                REEDS 600 DEELNEMERS VOOR DEN ELFSTEDENTOCHT. Friesland valt van de eene verbazing in de andere.
                </dc:title>
                <dc:type>artikel</dc:type>
                <dcx:DelpherPublicationDate>Wed Nov 20 01:00:00 CET 2013</dcx:DelpherPublicationDate>
                <dcx:issued>1893</dcx:issued>  
```

DST_papers_meta -> Papers / parsed, and addressable and enriched.
```
DST_papers_meta / 1 /  fulltext: 
                        Er is nog niet veel leven in de scheepvaart Doch het begint langzaam te komen Waal, Oude Maas en Dordtsche Kil worden opengebroken Waterweg Rotterdam en Amsterdam is open ...
                       title: Er is nog niet veel leven in de scheepvaart.

                 1 / paragraph_1: Doch het begint langzaam...
                 1 / utc_date: 1939-01-21:00:00:00z
                 1 / publisher: "Dagblad De Telegraaf"
                 1 / entities: [Q150747, ...]
                 1 / entities_raw:  

```
-----

## Process Structure

### A) Retrive Article


Getting the dst-set / newspaper id's complete

From the events metadata (e.g., title, date, ...) construct a search&retrieve query for newspaper article using event title and a a date range from date_y - 10 to date_y + 10 for each events. 

E.g.,
```
f"https://jsru.kb.nl/sru/sru?version=1.2&operation=searchRetrieve&x-collection=DDD_artikel&recordSchema=indexing&startRecord=1&maximumRecords=1&query=\"%s\" AND (date within \"%s %s\")"
```


Alternative: 
Willem Jan
>You can use PPN's to get complete newspaper-titles. I've added some example code,
>still needs some work for your goals, but it uses PPN's as identifiers for complete
>newspaper-titles.

You can iter over SRU results using the startRecord parameter,
(so the first request is just fetching the expexed nr of results (maxrecords=1),
and then in a loop fetch all identifiers and dates (maxrecords=10), store them on disk.




### B) Named-Entity Recognition

build a second Flask app, this time it will be a NER-wrapper,
before passing text to the actual NER-engine, do a quick sanity check,
so the response of the app will be something like:

ocr_bad: Flase
ners: [A, B, C, D]
ner_extended: [ {"A", type: ORG, start_pos, end_pos}, {"B", .. ]


We'll re-use the http://framework/ url's as request parameters to the http://ner/ app,  
in this form: http://ner/?target=dst_meta/1/fulltext, and get our response.

(Use the python3 lib - requests for this, and to get a quick measure on how 'correct' an OCR is,
some hacky rudementary implementation of a zipf's law will do..

so how manny of the total char as a percentage of the text are in:
``` string.ascii_letters
'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'
?
```


### C) Load Data 

Start implementing the cache-mechanism in the http://framework app,
we'll use NoSQL-couchdb for this.  https://couchdb.apache.org/

This might look like overkill for what we are doing,
but we'll use only 1% of the whole package,
so you only have to understand the verry basics of the CouchDB-engine,
for we'll only use it as a 'dumb-cache' system,
so we do not have to write complex nosql-queries,

just get the basics up and running, add, delete and mutate (a value) in a document.

So we can use this to store the results of the more 'expensive' operations, like NER-results.

### D) Disambiguate Person Entities
Start diambiguating the entities in between the newspaper articles using the context (e.g., same events, article publication time-frame, mentioned place --> assumtion should give enough context to disambiguate person entities.

All articles for event-1 (they are also within a given publishing time-frame)

Fuzzy-match in between given all person entities?

First, disambiguate within same article (multiple mention of the same person)


### E) Expand to Wikidata for Persistent identifier

Start exploring the wiki-data set, we'll use this as a gazetter later on to match our NER's, 
well store the records in SOLR later, but first look at the set a bit more in depth,
to see if we can make a pre-selection of things we want and things we want to ignore.

To work with wiki-data dumps is quite the task, since the compressed +/- 300 MB json dumps,
are not easy to work with and, is not quite in the form we want it to be,
since it's auto-generated semi-structured data, we'll have to be carefull with assumptions and look at the data itself.

(there are things like IS_PLACE, IS_HISTORICAL_PLACE, IS_PERSON expressed as Q-facts,
we can ignore most of the entires, but some need special treatment, 
for example, I'm unsure how re-direction pages are handled in wikidata,
and they do contain alternative labels for exising entities..
https://nl.wikipedia.org/wiki/Best_(doorverwijspagina)

```python
# Pseudocode: Building Person List Across Retrieved Articles for an Event
# Input: event, article_list (retrieved newspapers for the event)
# Output: person_list (global deduplicated persons with article metadata)

for event in event_list:
    person_list = []  # [{id: str, name: str, place: str, articles: [{article_id: str, metadata: dict}] }]
    for article in event.retrieved_articles:
        persons_in_article = article.persons  # [{name: , offset: }, {name: , offset: }, ...]
        persons_in_article_wit_identifier = article.persons  # [, {id: , name: , offset: }, ...]
        
        for person in persons_in_article:
            # Check if person already exists in event person_list (disambiguation)
            existing_person = find_person_in_list(person_list, person.name) # returns None or identifier
            
            if not existing_person:  # New person - add to list
                new_id = generate_unique_id()
                person_list.append({
                    id: new_id,
                    name: person.name
                })
            else:
                new_id = existing_person
            
            # Link current person from existing persons list
            persons_in_article_wit_identifier.append({
                    id: new_id, 
                    name: person.name, 
                    offset: person.offset 
            })
            
        # update  article.persons
        article.persons = persons_in_article_wit_identifier

 
```
