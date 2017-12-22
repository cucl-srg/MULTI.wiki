## Access to results and data

A copy of the paper and results can be found online [here](http://dl.acm.org/ft_gateway.cfm?id=1064220&ftid=315352&dwn=1&CFID=788165171&CFTOKEN=38033005). The original data referenced in the paper is publicly available at this [link](http://www.cl.cam.ac.uk/research/srg/netos/projects/archive/nprobe/data/papers/sigmetrics/index.html). Data analysis is performed using the [Weka toolkit](http://www.cs.waikato.ac.nz/ml/weka/).

## Experimental setup

Follow the setup instructions for Weka. To run Weka from Linux on Terminal, go to the directory and run: java -jar weka.jar

When the GUI opens up, click ‘Explore’ to open the data processing application.

Before classification can begin, a training data set needs to be uploaded. This dataset will be used to build the classification model. In the ‘Preprocess’ tab, open one of the entry0X.weka.allclass.arff files. All data must be prepared in this format before input into Weka.

![](https://github.com/cucl-srg/SUMMER2017/blob/master/WikiImages/Image1.png)

The ‘Attributes’ section allows you to select attributes (referred to as discriminators in the paper) and shows a histogram characterization of the data on the right. The data is color coded and sorted by the 249th attribute (last by default).
The ‘Classify’ tab allows you to run the model on the test data. Select the ‘Naive Bayes’ classifier in the ‘/weka/classifiers/bayes’ folder. To toggle the Kernel Estimator, click on ‘Naive Bayes’ after setting it as a classifier and toggle ‘useKernelEstimator’ to ‘True’.

![](https://github.com/cucl-srg/SUMMER2017/blob/master/WikiImages/Image2.png)

To load test sets, select the file under the ‘Supplied test set’ option. The output is produced on the screen to the right.

Note that the class ‘BULK’ comprises of ‘FTP-CONTROL’, ‘FTP-PASV’ and ‘FTP-DATA’, so all three classes should be treated as the same class for the purposes of production and evaluation of results.

## Reproduction of results(NB/NBK)

**Figure 5:** Select Entry01 as the training dataset and Entry02 as the test dataset. Remove any number of discriminators (except no. 266, the class) from the training set then start the classification. Note that the actual processing time will vary significantly (depending on the hardware of your machine), but there will still be a linear relationship between the number of  discriminators and the processing time.

**Table 6:** For the first row, select Entry01 as the training set for Naive Bayes(NB) or Naive Bayes with Kernel Estimation(NBK). Test the model on the merged data of Entry02-Entry10, which we shall refer to as Complement01. Repeat for each entry, training on Entry0X and testing on Complement0X. Finally, sum the total number of sucessful classifications across all the complement data and divide by the sum of the total number of classifications to get 65.26% and 93.50%.

**Table 7:** For the trust values, use the same procedures as in **Table 6**. Pick a class and sum the total number of correct classifications of that class across all complement datasets. Divide by the sum of all classifications of that class to get the average trust values for each class. The data can be found within the confusion matrices of the output.

**Table 8:** History does not record how we obtained the percentage of correctly classified bytes.

**Table 9:** Repeat the same procedure for **Table 7**, but with the Kernel Density Estimator applied.

## Fast Correlation-Based Filtering(FCBF)

![](https://github.com/cucl-srg/SUMMER2017/blob/master/WikiImages/Image3.png)

Return to the Weka GUI Chooser and select ‘Package Manager’ under ‘Tools’. Search for ‘fastCorrBasedFS’ and install the package onto your version of Weka.

![](https://github.com/cucl-srg/SUMMER2017/blob/master/WikiImages/Image4.png)

To perform FCBF filtering, go to the ‘Select attributes’ tab and perform the ‘FCBFSearch’ using the ‘SymmetricalUncertAttributeSetEval’ Attribute Evaluator. 

To perform standard ranking by Symmetric Uncertainty (details in Section 4.4 of the 2005 report), run the ‘Ranker’ search method under ‘SymmetricUncertAttributeEval’. This can also be done on the ‘Preprocess’ tab by applying the ‘AttributeSelection’ filter in ‘/weka/filters/supervised/attribute’. Click ‘AttributeSelection’ and select the corresponding evaluator and search function. Apply the filter and the attributes will be arranged by SU rankings.

## Reproduction of results(NB/NBK+FCBF)

**Table 10:**  Although the data says we used the FCBF method to derive the optimal number of discriminators, that is incorrect. The FCBF filtering always generates less than 10 discriminators for all of the training sets. We instead used Entry0X as the training set and ranked all 248 discriminators by SU. Then we tested a model built on the top N discriminators applied to Complement0X. For each X, we varied N to find the optimal number of discriminators. This is not FCBF prefiltering (we are optimizing by SU), but we will refer to this technique as FCBF for the remainder of the paper.

**Table 6:** Repeat the same calculations as in the unfiltered case. However, when testing on Complement0X, remember to use only the discriminators identified by **Table 10**. Calculate the average in the same way as above.

**Table 8:** History does not record how we obtained the percentage of correctly classified bytes.

**Table 11:** Repeat the calculations in **Table 7** but with the reduced set of discriminators as identified by Table 10 under the NB column.

**Table 12:** Repeat the calculations in **Table 7** but with the reduced set of discriminators as identified by Table 10 under the NBK column.

## Temporal stability

Return to this [link](http://www.cl.cam.ac.uk/research/srg/netos/projects/archive/nprobe/data/papers/sigmetrics/index.html) to download the dataset from 12 months later. It is labelled as Entry12. This will be the testing dataset for the remainder of this section.

**Table 13:** Repeat the same method as in **Table 6**, training on Entry01 to Entry10 and testing on Entry12. Remember to use the reduced attribute list if filtering is applied. Calculate the mean accuracy across all 10 entries.

**Table 14:** Repeat the same method as in **Table 7**. Use Entry12 as the testing set.

**Table 15:** Repeat the same method as in **Table 9**. Use Entry12 as the testing set.

## Identification of important discriminators

List the top 20 attributes as identified by SU ranking for each Entry0X training set. Rank all the attributes by their frequency of occurrence in the top 20 attributes and identify the 12 most frequent discriminators.



## Footnotes
**Figure 6** appears to be the histogram plot of attribute 37(named 49), the number of SACK packets sent from client to server. However, the actual histogram plot looks vastly different. Further work is required to reproduce the graph.