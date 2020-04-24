# 2.  **Web Interface User Manual**
## Running Saffron using the Web Interface

This section describes how to run Saffron term extraction and taxonomy construction steps through the web interface, as well as how to customize the configuration in the advanced mode.

There are 3 possible ways to run Saffron: 
*  By uploading a corpus

<div align="justify">The corpus has to be upload as a <strong>zip file</strong>. 
Because of the way Saffron works, the success of the analysis will substantially depend on the size of the corpus, and its domain specificity. Saffron is learning and constructing a domain from the whole corpus. It detects similarities or patterns across documents which are believed to belong to the <strong>specific domain of the corpus</strong> (as opposed to features and patterns specific to one or a few documents only). It is thus advised for best results to focus on a corpus that is meaningful for a domain, and composed of a <strong>significant amount of documents</strong>, in order to allow for the system to detect such recurrent patterns/features. Similarly, documents very short in size and/or containing a lot of noisy language (such as tweets) are unlikely to produce good results.</div>
</br>


*  By crawling a specific website (providing the url and the size of the crawling, per number of pages)


*  By uploading a Saffron JSON file version of the corpus (as described [here](saffron-json-file) )
 

 <img src="/uploads/6f8648a1e65d68204587394b219657b8/Saffron_web_interface.png" alt="web-interface" height="50%" width="50%"> 

   ### 2.1. [**Main process**](Default-Mode)

   ### 2.2. [**Advanced Mode**](Advanced-Mode)

   ### 2.3.  [**Review Mode**](Review-mode)

This section describes the "review mode", ie. the mode that allows to edit the results of Saffron (the terms extracted and the relations in the taxonomy) after running it as described above.