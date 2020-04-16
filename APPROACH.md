Saffron is a tool for providing multi-stage analysis of text corpora by means of state-of-the-art natural language processing technology. Saffron consists of a set of modules that individually provide distinct analysis of text. These modules are as follows

- _Corpus Indexing_: Analyses raw text documents in various formats and indexes
    them for later components
- [_Topic Extraction_] (topic-extraction): Extracts keyphrases that are the topics of each single document in a collection. 
- _Author Consolidation_: Detects and removes name variations from the list 
    of authors of each document
- _DBpedia Lookup_: Links topics extracted from a document to URLs on the 
    Semantic Web
- _Document-Topic Analysis_: Analyses the topics of a document and finds the relative
    importance of these topics
- _Author-Topic Analysis_: Associates authors with particular documents and 
    identifies the importance of the document to each author
- _Topic Similarity_: Measures the relevance of each topic to each other topic

- _Author Similarity_: Measures the relevance of each author to each other
    author
- _Taxonomy Extraction_: Organizes the topics into a single hierarchical 
    graph that allows for easy browsing of the corpus and deep insights.