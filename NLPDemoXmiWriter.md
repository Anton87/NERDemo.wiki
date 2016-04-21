# NLPDemoXmiWriter

Project url: **https://github.com/Anton87/NERDemo/wiki/NLPDemoXmiWriter**

Please, write your contact info [here](https://docs.google.com/document/d/1N5cU4ePBWDFS4aToIBQccx_ygce9j-HMoCcb7BTxhAI/edit)

***

This is a simple application that reads all the text present in a file and prints to the console:

1. sentences
2. tokens
3. POSs
4. lemmas
5. named-entities 
6. constituency-based parse trees.

Then, it saves the results to a file in xmi format.

The application uses UIMA and DKPro.

## Prerequisites

### JDK 7+

Download and install the Java SE Development Kit 7 or higher from the Oracle Java Site.

### UIMA

Go to https://uima.apache.org/downloads.cgi and download the latest binary distribution of UIMA.  

Decompress the archive and set the $UIMA_HOME environmental variable to the
UIMA distribution directory. If you use Linux or Mac please set the variable with:

```
export UIMA_HOME="path/to/dir/of/uima"
```

Add the line to  ~/.bashrc or ~/.bash_profile in order to automatically set the variable in the future.

### Maven


You will need Maven for building this project. Install maven for your operating system (e.g. sudo apt-get install maven).  


## Installation

Clone the NERDemo project repository with:

```
$> git clone https://github.com/Anton87/NERDemo NERDemo
```

Go to the project main directory and type:

```
$> mvn clean
```

This cleans up artifacts created by prior builds.

Then, type:

```
$> mvn compile
```

This compiles the source code of the project.

Then

```
$> mvn dependency:copy-dependencies package
```

This takes the compiled code and package it in its distributable format, such as a JAR.

## Running the NLPDemoXmiCas application

```
$> ./NLPDemoXmiCas.sh <src file> <dest dir>
```

Look into the NERDemoXmiCas.sh script to figure out what is happening.

The first time you run the application, it will take time since it is downloading JARs and model files.

The NLPDemoXmiCas application takes in input two parameters:
 - srcFile -- the path of a file contaning text in English language;
 - destDir -- the name of the directory where to save the output in [xmi](https://en.wikipedia.org/wiki/XML_Metadata_Interchange) format.

The data folder contains a file, *data/document.txt*, which contains the following text:
```
Pierre Vinken, 61 years old, will join the board as a nonexecutive director Nov. 29...

```

To launch the application, type:
```
$> ./NLPDemoXmiCas.sh data/document.txt outputXmi
```
<!---
The application performs:

1. text segmentation
 * 1.1 sentence splitting
 * 1.2 tokenization
2. lemmatization
3. POS tagging
4. named entity recognition
5. constituency-based parsing
-->

The result of the processing are written in xmi format in the file *outputXmi/document.txt.xmi*.

In addition, the application outputs the processing results to the console. The output should look something like this

```
== Sentence ==
  TOKEN            LEMMA      CPOS       POS        
  Pierre           Pierre     NP         NNP        
  Vinken           Vinken     NP         NNP        
  ,                ,          PUNC       ,          
  61               61         CARD       CD         
  years            year       NN         NNS        
  old              old        ADJ        JJ         
  ,                ,          PUNC       ,          
  will             will       V          MD         
  join             join       V          VB         
  the              the        ART        DT         
  board            board      NN         NN         
  as               as         PP         IN         
  a                a          ART        DT         
  nonexecutive     nonexecutive ADJ        JJ         
  director         director   NN         NN         
  Nov.             Nov.       NP         NNP        
  29               29         CARD       CD         
  .                .          PUNC       .          

  -- Named Entities --
  ENTITY           TOKENS    
  person           Pierre Vinken

  -- PennTree --
  (ROOT (S (NP (NP (NNP Pierre) (NNP Vinken)) (, ,) (ADJP (NP (CD 61) (NNS years)) (JJ old)) (, ,)) (VP (MD will) (VP (VB join) (NP (DT the) (NN board)) (PP (IN as) (NP (DT a) (JJ nonexecutive) (NN director))) (NP (NNP Nov.) (CD 29)))) (. .)))

```

The text **==Sentence==** begins the output for a new sentence.

The first column contains the token text.

The second column contains the lemma corresponding to a given token.

The third column contains the chunk POS assigned to a given token.

The fourth column contains the POS assigned to a given token.

The named entities appearing in each sentence are listed below the **--Named Entities--** text.

The constituency-based parse tree in [Penn](https://www.cis.upenn.edu/~treebank/) format for a sentence is reported below the **--PennTree--** text.


## Code Walk-through

The NLPDemoXmiCas application performs the following steps:

- Read English text from the file passed in input
- Perform sentence boundary detection and tokenization
  using OpenNLP
- Perform lemmatization using !LanguageTool
- Perform named-entity recognition using OpenNLP
  - include models for recognizing person, organization and location
    names
- Perform constituency-based parsing using the Berkeley Parser
- Write the results in xmi format to the output file
- Print the results to the console

```java
// NLPDemoXmiCas

public class NLPDemoXmiCas
{
    public static void main( String[] args ) throws Exception {
    	
    	// get input text file 
    	String inputFile = args[0];
    	
    	// get output directory
    	String outputDir = args[1];  
    	
    	// Assemble the pipeline
    	JCasIterable pipeline = new JCasIterable(
    			
    			/*
    			 * Read text from the file passed in input. 
    			 */
    			createReaderDescription(TextReader.class,
    					TextReader.PARAM_SOURCE_LOCATION, inputFile, 
    					TextReader.PARAM_LANGUAGE, "en"),

    			/* 
    			 * Perform tokenization and sentence boundary detection 
    			 * using OpenNLP. 
    			 */
    			createEngineDescription(OpenNlpSegmenter.class),
    			
    			/*
    			 * Perform lemmatization using !LanguageTool. 
    			 */
    	        createEngineDescription(LanguageToolLemmatizer.class),
    	        
    	        /*
    	         * Perform part-of-speech tagging using OpenNLP.
    	         */
    			createEngineDescription(OpenNlpPosTagger.class),
    	        
                /*
                 * Perform named entity recognition using Penal.
                 */
                createEngineDescription(OpenNlpNameFinder.class,
                        OpenNlpNameFinder.PARAM_VARIANT, "person"),
                createEngineDescription(OpenNlpNameFinder.class,
                        OpenNlpNameFinder.PARAM_VARIANT, "organization"),
                createEngineDescription(OpenNlpNameFinder.class, 
                		OpenNlpNameFinder.PARAM_VARIANT, "location"),
                	
                /*
                 * Perform constituency parsing using Berkeley Parser.
                 */
                createEngineDescription(BerkeleyParser.class,
                		BerkeleyParser.PARAM_WRITE_PENN_TREE, true),
    	        
                /*
                 * Write output in XMI format for inspection in 
                 * UIMA CAS Visual Debugger.
                 */
                createEngineDescription(XmiWriter.class,
                		XmiWriter.PARAM_TARGET_LOCATION, outputDir));
                		//XmiWriter.PARAM_TYPE_SYSTEM_FILE, new File(outputDir, "TypeSystem.xml").toString()));
    	
    	// Run and show results in console
        for (JCas jcas : pipeline) {
            for (Sentence sentence : select(jcas, Sentence.class)) {
                System.out.printf("%n== Sentence ==%n");
                System.out.printf("  %-16s %-10s %-10s %-10s %n", "TOKEN", "LEMMA", 
                		"CPOS", "POS");
                
                // Print tokens, lemmas, chunk POSs ad POSs
                for (Token token : selectCovered(Token.class, sentence)) {
                    System.out.printf("  %-16s %-10s %-10s %-10s %n",
                            token.getCoveredText(),
                            token.getLemma() != null ? token.getLemma().getValue() : "",
                            token.getPos().getClass().getSimpleName(),
                            token.getPos().getPosValue());
                }
                	
                // Print named entities 
                System.out.printf("%n  -- Named Entities --%n");
                System.out.printf("  %-16s %-10s%n", "ENTITY", "TOKENS");
                for (NamedEntity ne : selectCovered(NamedEntity.class, sentence)) {
                    System.out.printf("  %-16s %-10s%n", ne.getValue(), ne.getCoveredText());
                }                
               
                // Print constituency-based parse trees in Penn format
                System.out.printf("%n  -- PennTree --%n");
                List<PennTree> trees = new ArrayList<PennTree>(selectCovered(PennTree.class, sentence));
                System.out.printf("  %s%n%n", trees.get(0).getPennTree());
            }
        }
    }
}
```

### 1. Creating a new pipeline

The [JCasIterable](https://uima.apache.org/d/uimafit-2.1.0/api/org/apache/uima/fit/pipeline/JCasIterable.html#JCasIterable-org.apache.uima.collection.CollectionReaderDescription-org.apache.uima.analysis_engine.AnalysisEngineDescription...-) constructor takes as input a CollectionReaderDescription and list of AnalysysEngineDescription and assembles a new pipeline.

```java
JCasIterable pipeline = new JCasIterable(...)
``` 

The function createReaderDescription takes in input a [CollectionReader](https://uima.apache.org/downloads/releaseDocs/2.3.0-incubating/docs/api/org/apache/uima/collection/CollectionReader.html) class together with a set configuration parameters and instantiate the CollectionReader with the specified class. A CollectionReader is used to iterate over the elements of a Collection (e.g. a document, a list of documents, etc..).

The following piece of code instantiates a collectionReader which reads text from a document. The path of the document to read is passed as argument to the configuration parameter `PARAM_SOURCE_LOCATION`. The language of the text in the document is passed as argument to the `PARAM_LANGUAGE` parameter.

```java
createReaderDescription(TextReader.class,
    TextReader.PARAM_SOURCE_LOCATION, inputFile, 
    TextReader.PARAM_LANGUAGE, "en")
```

The function createEngineDescription takes in input an [AnalysisComponent](https://uima.apache.org/downloads/releaseDocs/2.3.0-incubating/docs/api/org/apache/uima/analysis_component/AnalysisComponent.html)<sup>[*](#myfootnote1)</sup> class together with a set of configuration parameters and instantiates the AnalysisEngine from the AnalysisComponent class specified. An AnalysisEngine analyzes the document text in a JCas object.

The following piece of code creates an AnalysisEngine from the OpenNLPSegmenter annotator that performs tokenization and sentence boundary detection.
```java
createEngineDescription(OpenNlpSegmenter.class)
```

The following piece of code creates an AnalysisEngine from the LanguageToolLemmatizer annotator that performs lemmatization.
```java
createEngineDescription(LanguageToolLemmatizer.class)
````

The following piece of code creates a list of AnalysisEngines from the OpenNlpNamedFinder annotator that performs named-entity recognition. The name of the model to use (e.g. person, location etc...) is passed as argument to the `PARAM_VARIANT` configuration parameter. 

```java
// instantiate the OpenNlpFinder annotator for recognizing person names
createEngineDescription(OpenNlpNameFinder.class,
    OpenNlpNameFinder.PARAM_VARIANT, "person"),	

// instantiate the OpenNlpFinder annotator for recognizing organization names
createEngineDescription(OpenNlpNameFinder.class,
    OpenNlpNameFinder.PARAM_VARIANT, "organization"),

// instantiate the OpenNlpFinder annotator for recognizing locaton names
createEngineDescription(OpenNlpNameFinder.class, 
    OpenNlpNameFinder.PARAM_VARIANT, "location")
```

The following piece of code creates an AnalysisEngine from the BerkeleyParser annotator that performs constituency-based parsing. It also sets to true the configuration parameter `PARAM_WRITE_PENN_TREE` so that each sentence is annotated with a PennTree annotation containing the whole parse  tree in Penn format.
```java
createEngineDescription(BerkeleyParser.class,
    BerkeleyParser.PARAM_WRITE_PENN_TREE, true) // add an annotation with parse tree in Penn format
```

The following piece of code instantiates an AnalysisEngine from the XmiWriter annotator that write the output to file in XMI format. The path of the directory where to save the results is passed as argument to the configuration parameter `PARAM_TARGET_LOCATION`.
```java
createEngineDescription(XmiWriter.class,
     XmiWriter.PARAM_TARGET_LOCATION, outputDir));
```

### 2. Running the pipeline and showing results 
 
The next snippet of code iterates over all the elements in the pipeline JCasIterable object. Each element in the iterable is a JCas containing a single document. 
The documents are read by the TextReader collection reader and processed by the annotators OpenNlpSegmenter, LanguageToolLemmatizer, etc...

In this case the iterable contains only a single JCas corresponding to the text document *data/document.txt* passed as argument to the `TextReader.PARAM_SOURCE_LOCATION` configuration parameter. 
```java
for (JCas jcas : pipeline) {
    ...
}
```

This snippet of code iterates over all the sentences present in the JCas corresponding to a single document.

```java
for (Sentence sentence : select(jcas, Sentence.class)) {
    ...
}
```

This piece of code prints information about the tokens present in a given sentence: text, lemma, coarse and fine-grained POSs.
```java
for (Token token : selectCovered(Token.class, sentence)) {
    System.out.printf("  %-16s %-10s %-10s %-10s %n",
        token.getCoveredText(),
        token.getLemma() != null ? token.getLemma().getValue() : "",
        token.getPos().getClass().getSimpleName(),
        token.getPos().getPosValue());
    }
}
```

This snippet of code prints information about the named-entities appearing in a given sentence.
```java
System.out.printf("%n  -- Named Entities --%n");
System.out.printf("  %-16s %-10s%n", "ENTITY", "TOKENS");
for (NamedEntity ne : selectCovered(NamedEntity.class, sentence)) {
    System.out.printf("  %-16s %-10s%n", ne.getValue(), ne.getCoveredText());
}                 
```

The last snippet of code prints the constituency-based parse tree of a sentence in Penn format.
```java
System.out.printf("%n  -- PennTree --%n");
List<PennTree> trees = new ArrayList<PennTree>(selectCovered(PennTree.class, sentence));
System.out.printf("  %s%n%n", trees.get(0).getPennTree());
```



### Show results in the UIMA CAS Visual Debugger

To show the results in the UIMA CAS Visual Debugger, type:

```
java -cp ${UIMA_HOME}/lib/uima-core.jar:${UIMA_HOME}/lib/uima-tools.jar org.apache.uima.tools.cvd.CVD
```

* Click on File -> Read Type System File
  * Select the file *outputXmi/typesystem.xml* in the project dir
* Click on File -> Read Xmi CAS File
  * Select the file *outputXmi/document.txt.xmi* in the project dir

Let assume that we want to highlight the named-entities appearing in the text.
From the upper left sub-panel called *Analysis Results*:
 * Click with the right button on AnnotationIndex > uima.tcas.Annotation > de.tudarmstadt.ukp.dkpro.core.api.ner.type.NamedEntity
 * Select **Show annotations: de.tudarmstadt.ukp.dkpro.core.api.ner.type.NamedEntity** from the menu

The output should looks something like this: [[https://raw.githubusercontent.com/Anton87/NERDemo/master/img/cvd.jpg|alt=cvd]]


## Importing the project into Eclipse

### Maven

If you use Eclipse please install the M2E plugin. Go to Help > Install new software... and search for m2e.  


### Importing the project into Eclipse

- Open Eclipse
- Click on File -> Import -> Maven -> Existing Maven Projects 
- Select the NERDemo project folder and click on Finish

***
The code in this tutorial was partly based on the code of the [PipelineFullyMixed](https://github.com/dkpro/dkpro-core-tutorial/blob/master/h_da-tutorial/h_da-tutorial-dkpro/src/main/java/de/tudarmstadt/ukp/tutorial/dkpro/PipelineFullyMixed.java) class.

<a name="myfootnote1">*</a> Annotator
