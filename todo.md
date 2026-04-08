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
  
#### Tasks (<=30 mins)
deal with one example events: 2e expeditie naar nias 
- [x] show src using the framework app
- [x] parse and enrich src metadata
- [x] load src metadata to couchDB 
- [ ] harvest article based on this event
- [ ] load dst metadata to couchDB 

deal with NER