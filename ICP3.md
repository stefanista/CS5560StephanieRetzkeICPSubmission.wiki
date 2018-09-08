ICP3 Wiki

Spark Code
![](https://github.com/stefanista/CS5560StephanieRetzkeICPSubmission/blob/master/ICP3KDM/SparkCode.JPG)

The program gets the abstracts from sentenceSample. Then it maps the file to an array line by line. Each line is the processed by the CoreNLP to extract and return the triplets. Below is a picture of the output printed into the console. The rest of it is in SparkOpenIEOutput.txt file.

Spark Output
![](https://github.com/stefanista/CS5560StephanieRetzkeICPSubmission/blob/master/ICP3KDM/SparkOpenIEConsole.JPG)

In this example triplet taken from the file (exercise,has received,attention,1.0). The first word "exercise" is the subject, "has received" is the preposition, and "attention" is the object. The triplets have a score representing confidence but we aren't concerned with that. 

World Net Code
![](https://github.com/stefanista/CS5560StephanieRetzkeICPSubmission/blob/master/ICP3KDM/WorldNetCode.JPG)

The program gets the abstracts from the sample file. It then maps the lines to an array similar to the Spark CoreNLP code. Then each word in each line is placed in an array. If the word is in fact a word, the synonyms for that word are found by WordNet and placed in an array. Then they are printed to the console. The output can be found in the file WordNetOutput.txt


World Net Output
![](https://github.com/stefanista/CS5560StephanieRetzkeICPSubmission/blob/master/ICP3KDM/WorldNetConsole.JPG)


In this example taken from the file "special:especial,exceptional,extra,extraordinary,limited,particular,peculiar,primary,specialised,specialized" the word "special" was gathered from one of the abstracts. It then lists all of the synonyms for that word. Oddly enough it includes "especial" which is "special" in Spanish.
