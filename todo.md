#### Project (>30mins)
- NER Wrapper
  - [x] run GysBERT: https://huggingface.co/emanjavacas/GysBERT 
  - [ ] Train GysBERT: see if we can gen [this](https://github.com/vera-pro/Dutch-NER-LT4HALA/blob/main/%5B1.1%5D%20train%20GysBERT.ipynb) script running 
  - [ ] Evaluate the GysBERT pretrained model   
  - [ ] differences/advantage in between m-bert or BERTje with GysBERT

- Place Disambiguation
  - [ ] run DeezyMatch for place disambiguation 
- Explore Data 
  - [ ] look into data (what does it contain? Can I evaluate current NER with this? Does this overlaps with my samples of articles related to events?)
  - [ ] [Europeana Newspapers NER](https://lab.kb.nl/dataset/europeana-newspapers-ner) : https://kbresearch.nl/static/data/
- Entity Disambiguation
  - [ ] Disambigute the entities in between the newspaper articles using the context (e.g., same events, article publication time-frame, mentioned place --> assumtion should give enough context to disambiguate person entities)
- Entity Linking
  - [ ] ??? 
- Data Description
  - [x] what type of event we are selecting
  - [x] what article we are recieving
  - [ ] what is the publication years range for the harvest articles
  
#### Tasks (<=30 mins)
deal with one example events: 2e expeditie naar nias 
- [x] show src using the framework app
- [x] parse and enrich src metadata
- [x] load src metadata to couchDB 
- [x] harvest article based on this event
- [x] load dst metadata to couchDB 

#### Research Tasks 
##### Events list: 
We are only successful to extract article for 10 events out of a list of 325. The reason for this drop is the followig: 
- no date and no description: that leave us with 67 events
- the articles do not have exact match of the event title, at least within the +/- 10 years of the start date of the events
- [ ] how do we quanitfy or ensure if the matched articles are a `true` match for the given event.
- [ ] where do we find list of events which might be a better match or with alternate title for the same events. E.g., like wikidata style

##### Named Entity Recognition
My assumption is GysBERT trained on AI-trainset would just work. 
- [ ] The question remains what advantage is here. Basically answer why not the others? 

##### Assigning Place Identifier: 
- [ ] what method? 
- [ ] quantify success

##### Person Disambiguation: 
- [ ] what method? 
- [ ] quantify success

##### Think about if all these are successful then what? 
- [ ]
- [ ]

##### Constructing KG out of the articles, explaining relationship of person with histevents (wishful for now): 