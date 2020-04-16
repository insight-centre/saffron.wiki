  # 2.1.  [**Running Saffron**](run-saffron)

There are 3 possible ways to run Saffron: 

*  ##### By uploading a corpus

<div align="justify">The corpus has to be upload as a <strong>zip file</strong>. 
Because of the way Saffron works, the success of the analysis will substantially depend on the size of the corpus, and its domain specificity. Saffron is learning and constructing a domain from the whole corpus. It detects similarities or patterns across documents which are believed to belong to the <strong>specific domain of the corpus</strong> (as opposed to features and patterns specific to one or a few documents only). It is thus advised for best results to focus on a corpus that is meaningful for a domain, and composed of a <strong>significant amount of documents</strong>, in order to allow for the system to detect such recurrent patterns/features. Similarly, documents very short in size and/or containing a lot of noisy language (such as tweets) are unlikely to produce good results.</div>


* ##### By crawling a specific website
Provide the url and the size of the crawling wanted (per number of pages to crawl)


* ##### By uploading a Saffron JSON file
The corpus can be represented in a Saffron-specific JSON format (using the following template [here](saffron-json-file) ). This is the format that should be used to store metadata, as well as for the Author similarity step.
 

<div align="center"> <img src="/uploads/6f8648a1e65d68204587394b219657b8/Saffron_web_interface.png" alt="web-interface" height="50%" width="50%"> </div>


It is then possible to run Saffron in the default mode by clicking "Go", or to specify features and options by ticking the "advanced mode" box before clicking "Go"

<div align="center">![advanced_option_box](uploads/a83ec87bec32a6d06cf9c14c407ab7e2/advanced_option_box.png)</div>


   ## 2.1.1.  [**Default**](run-saffron#211-default) 


   ## 2.1.2.  [**Advanced**](run-saffron#212-advanced)
      

   ### a.  [**Term Extraction**](run-saffron#a-term-extraction) 


   #### b.  [**Taxonomy Construction**](run-saffron#b-taxonomy-construction)