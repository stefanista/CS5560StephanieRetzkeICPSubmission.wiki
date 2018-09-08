ICP3 Wiki

Spark Code
![](https://github.com/stefanista/CS5560StephanieRetzkeICPSubmission/blob/master/ICP3KDM/SparkCode.JPG)

The program gets the abstracts from sentenceSample. Then it maps the file to an array line by line. Each line is the processed by the CoreNLP to extract and return the triplets. Below is a picture of the output printed into the console. The rest of it is in SparkOpenIEOutput.txt file.

Spark Output
![](https://github.com/stefanista/CS5560StephanieRetzkeICPSubmission/blob/master/ICP3KDM/SparkOpenIEConsole.JPG)

In this example triplet taken from the file (exercise,has received,attention,1.0). The first word "exercise" is the subject, "has received" is the preposition, and "attention" is the object. The triplets have a score representing confidence but we aren't concerned with that. 

World Net Code
![](https://github.com/stefanista/CS5560StephanieRetzkeICPSubmission/blob/master/ICP3KDM/WorldNetCode.JPG)



World Net Output
![](https://github.com/stefanista/CS5560StephanieRetzkeICPSubmission/blob/master/ICP3KDM/WorldNetConsole.JPG)

