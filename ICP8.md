### 1. Perform the following Steps:

**Tasks:**

     1. Take Two or more Abstract.
     2. Perform OpenIE (triplet extraction) on the Abstracts by using python and have Triplets ready for ontology <S,P,O>.
     3. Create the ontologies from the triplet using Protégé tool and:
           a.List the unique Predicates <P>
           b.List the unique Subjects <S> 
           c. List the unique Objects <O> 
     4. Display your ontologies using VOWL  (http://www.visualdataweb.de/webvowl/)


## 1. Abstract  Files

### Abstract 1: 

He took charge of his family's real-estate business in 1971, renamed it The Trump Organization, and expanded its operations from Queens and Brooklyn into Manhattan. The company built or renovated skyscrapers, hotels, casinos, and golf courses.

### Abstract 2: 

Trump later started various side ventures, mostly by licensing his name.


## a.Report the entities.
![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP7/Figures/2_Entities_Classes.png)


## 2. Perform OpenIE (triplet extraction) on the Abstracts by using python and have Triplets ready for ontology <S,P,O>.

## Note: 

In this ICP  i got better results with spacy and textacy. I also implemented CoreNLP API. Results  i have projected only specific to spacy and textacy in VOWL.

### Triplet Extraction using Spacy and Textacy:

![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP8/Figures/ICP8_2_spacy.png)


### Triplet Extraction using coreNLP:

![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP8/Figures/ICP8_2.png)

## 3. Create the ontologies from the triplet using Protégé tool and:
           a.List the unique Predicates <P>
           b.List the unique Subjects <S> 
           c. List the unique Objects <O> 

![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP8/Figures/ICP8_3.png)

## 4. Display your ontologies using VOWL  (http://www.visualdataweb.de/webvowl/)

### a. OWL File
![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP8/Figures/ICP8_OWL.png)

### b. Using VOWL 
![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP8/Figures/ICP8_4.png)



