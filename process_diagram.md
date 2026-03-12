
```mermaid

flowchart TD

%% Core data layers
SRC[/"SRC</br>(Events List)"/]
SRC_META[/"SRC_meta</br>(Parsed + Enriched Events)"/]

DST[/"DST</br>(List of Article Didl)"/]
DST_META[/"DST_meta</br>(Parsed + Enriched Articles)"/]

ENT("ENT</br>(Wikidata Dump)")
ENT_META[/"ENT_meta</br>(Parsed Entities)"/]


%% Process: Parsing
PRS_SRC["Parse Event Metadata"]
PRS_DST["Parse Article Metadata"]

%% Process: Data dump
GET_DST["Get article"]
SRC_META-->GET_DST-->DST
GET_DST-->PRS_DST-->DST_META

%% Relationships
SRC --> PRS_SRC --> SRC_META
ENT --> ENT_META

%% Indexing
INDEX_SRC[(Index</br>SRC_meta)]
INDEX_DST[(Index</br>DST_meta)]
INDEX_ENT[(Index</br>ENT)]

%% load
SRC_META -->|load| INDEX_SRC
DST_META -->|load| INDEX_DST


```