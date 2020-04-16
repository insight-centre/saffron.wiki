The same information is available in the [README.md] (https://gitlab.insight-centre.org/johmcc/saffron/blob/fedeff854daeb95cd85edabfddd8a13ce5bb344f/README.md) document of the repository.

## Installation
------------

Saffron requires the use of [Maven](https://maven.apache.org/) to be installed and 
can be built with the following commande

    mvn install

Saffron depends on some number of resources and these can be obtained with the
following script

    ./install.sh

Alternatively Saffron can be used in a Docker image as follows

    docker pull insightcentre/saffron
    docker run -it insightcentre/saffron bash

## Running
-------

### Web Interface

To start the Saffron Web server, choose a directory for Saffron to create
the models (the directory has to be empty) and run the command as follows:

    ./saffron-web.sh output-folder/

Then open in a browser: http://localhost:8080/
The results will be generated in saffron/web/output-folder

Explanation on the Web interface [here] (web-interface)

### Command Line Interface


All steps of Saffron can be executed by running the `saffron.sh` script. This 
script takes two arguments

1. The corpus, which may be 
    1. A folder containing files in TXT, DOC or PDF
    2. A zip file containing files in TXT, DOC or PDF
    3. A Json metadata file describing the corpus (see [Saffron Formats](FORMATS.md))
2. The output folder to which the results are written

For example

    ./saffron.sh corpus.json output/

The following results are generated

* `corpus-unconsolidated.json`: The unconsolidated corpus metadata
* `domain-model.json`: The domain model (domain specific keywords)
* `topics-extracted.json`: The initial unfiltered list of extracted topics
* `doc-topics-extracted.json`: The connection of these topics to documents
* `corpus.json`: The corpus metadata
* `topics-dbpedia.json`: The topics with DBpedia links
* `doc-topics.json`: The document topic map with weights
* `topics.json`: The topics with weights (and DBpedia links)
* `author-topics.json`: The connection between authors and topics
* `topic-sim.json`: The topic-topic similarity graph
* `author-sim.json`: The author-author similarity graph
* `taxonomy.json`: The final taxonomy over the corpus
