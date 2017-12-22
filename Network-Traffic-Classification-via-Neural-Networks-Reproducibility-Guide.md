# Access to results and data

A copy of the paper and results can be found online here[FILL IN LINK].  Data analysis is performed using the [TensorFlow framework](https://www.tensorflow.org/install/) and the [Weka toolkit](http://www.cs.waikato.ac.nz/ml/weka/). The 10 datasets used in the report are available [here](http://www.cl.cam.ac.uk/research/srg/netos/projects/archive/nprobe/data/papers/sigmetrics/index.html). The report also uses [data from 1 year later](http://www.cl.cam.ac.uk/research/srg/netos/projects/archive/nprobe/data/papers/sigmetrics/entry12.weka.allclass.arff.gz) and [data from 3 years later](https://www.cl.cam.ac.uk/research/srg/netos/projects/brasil/data/Day3.PF.arff.gz). We refer to the 3 datasets as Day1 (10 sets), Day2 and Day3 data respectively.

# Using Weka

The [wiki page](https://github.com/cucl-srg/SUMMER2017/wiki/Internet-Traffic-Classification-Using-Bayesian-Analysis-Techniques-(Moore,-Zuev-%5B2005%5D)-Reproducibility-Guide) for ‘Internet Traffic Classification Using Bayesian Analysis Techniques’  explains how to set up the Weka toolkit and use it to perform Naive Bayes classification with the Kernel Density Estimation. It also shows how to perform the Symmetric Uncertainty ranking and how to remove attributes from .arff files.

To apply the C4.5/J48 method, go to the ‘Classify’ tab and select the ‘J48’ method in the ‘/weka/classifiers/trees’ folder. 

# Using TensorFlow

Follow the instructions on this [link](https://www.tensorflow.org/install/install_linux) to download and install TensorFlow. Download the sample [Neural Network](https://github.com/cucl-srg/SUMMER2017/blob/master/dataset_scripts/netclassexample.py) python script.

When running the script, pass in the location of the training set as the first argument, the location of the test set as the second argument, the location of the model directory as the third argument. If you want to extract model parameters (eg: weights at each node, global step size) modify ‘other results’ section of the code, using **classifier.get_variable_value()**, and writing it into own text file. 

### To change step number:
Change in classifier fit as below:
**classifier.fit(input_fn=get_train_inputs, steps = 20000, monitors=[validation_monitor])**

### To change classifier parameters:
Example classifier below:  
**classifier = tf.contrib.learn.DNNClassifier(feature_columns=feature_columns,  
                                              hidden_units=[12],  
				activation_fn=tf.tanh,  
                                              n_classes=12,  
                                              model_dir="sys.argv[3]",  
			       config=tf.contrib.learn.RunConfig(save_checkpoints_steps=100))**
Set activation function as either tf.tanh, tf.sigmoid, tf.nn.relu 
Set number of nodes in hidden layers with hidden_units

### To test the model on a different test dataset:
Set step number to 0
Put in different test file as argument 

### For early stopping rounds/convergence:  
**validation_monitor = tf.contrib.learn.monitors.ValidationMonitor(**  
		**input_fn = get_test_inputs,**  
		**every_n_steps=100,**  
		**eval_steps=1,**    
		**early_stopping_metric="accuracy",**  
		   **early_stopping_metric_minimize=False,**  
  		  **early_stopping_rounds=500,**  
		**metrics=validation_metrics)**  
Set metric to either accuracy (with minimize = False) or loss (with minimize = True)

### To have the file in correct format:
Open in weka, select and delete attributes as desired (often appropriate to delete attributes with missing data, especially as does not work with current normalization method)
Save as other file
Use datasetmodify.sh function to change into correct csv format
Remember to change the dimension of the feature_columns depending on the number of attributes used


# Data preprocessing

Download all the code from [this link](https://github.com/cucl-srg/SUMMER2017/tree/master/dataset_scripts). All the code is written to be executed from the directory containing it. Running code from different directories may result in scripts not being found.

To get execute permission for scripts, run the command **chmod +x ./scriptname.sh** for scriptname.sh. 

## Converting .arff to .csv
TensorFlow can only accept data in a .csv format with a specific header. To convert the .arff files to .csv, use the Bash script ‘datasetmodify.sh’. The command **./datasetmodify.sh path/to/file/filename.arff** will run the script on filename.arff, converting it to a .csv file. It also removes the .arff headers and appends the correct TensorFlow headers. A backup .arff.bak file for the original data will also be created.

## Splitting datasets

The command **./createdataset.sh X filename.arff** takes the dataset filename.arff and splits the data into X independent datasets, each containing an equal number of flows from each class (stratified split). If the number of flows from a class is not divisible by X, all remaining flows will be placed in the final dataset. The files are labelled split0 to split(X-1). Next, the function calls on the ‘datasetmodify.sh’ script to prepare the split files into .csv and attaches the TensorFlow headers.

## Splitting BULK into FTP classes (Day3) 
Day3 data needs to be processed to follow the same format as Day1 and Day2 data. First, run the script **./convertclasses.sh path/to/file/Day3.arff** which splits the BULK class into FTP-DATA, FTP-CTRL and FTP-PASV. Then use the datasetmodify.sh script to convert it to a .csv file.

# Reproduction of results
### Figure 6
* Use Symmetric Uncertainty ranking on entry01-10.
* Use Weka to modify .arff files and reduce the number of attributes
* Use the normalization method indicated on the paper
* Each trained to 3000 steps (can also train until convergence…)
* Stratified cross-validation – 1 in 10. Trained on 9, tested on 1, average of all the testing values. 

### Table 3: List of Attributes
* Choose attributes that most appear in the ‘effective’ range. See the [files for the report](https://github.com/cucl-srg/SUMMER2017/tree/master/FilesForReport).

### Figure 7: Reduction by weight
* Take out all attributes with missing data – comes down to a reduced list of 205 attributes (no good way to deal with missing data)
* Trained on : 1complement (entries 2-10)
* Tested on : entry1
* Step number = 10,000 

### Table 4: Total flow accuracy for different numbers of attributes
* Trained on : 1complement (entries 2-10)
* Tested on : entry1
* Attributes used: Top XX attributes as indicated by SU 
* All tested up to 5000 steps
* Ranked attributes by their highest weight between the attributes and nodes. As non-linear activation functions, we couldn’t perform any additions.

### Table 5: Per-class precision for different numbers of attributes
* Same methods as Table 4, extracting per-class precision 

### Table 6: Per-class recall for different numbers of attibutes
* Same methods as Table 4, extracting per-class recall

### Table 7: Top 10 attributes as determined by connection weights
* Extract weights on input layer (using classifier.get_variable_value())
* Select highest weight going into hidden layer for each attribute (absolute value).
* Rank by largest weight
* Select top ten attributes (treating the 13 attributes extracted by port number (attribute 4) as one)

### Figure 8: Tanh, Sig, Relu graph
* Trained on: 1complement (entries 2-10)
* Tested on: entry1
* Attributes used : Set I (the set of attributes which had been assigned the highest weights)
* Steps: 5000

### Figure 9: Accuracy of optimized model, same day
* Trained on : 1 complement 
* Tested on: Entry 1 
* Attributes used: Set I 
* Steps = 20,000

### Figure 10: Accuracy of optimized model, after 12 months
* Trained on : Appended Entries 1-10
* Tested on: Entry 12
* Attributes used: Set I 
* Steps = 10,000

### Table 8: Temporal stability of different classification schemes (12 months)
* True results Train: 1 complement
* True results Test : entry 1
* Delay results Train : Appended Entries 1-10
* Delay results Test: Entry 12
* Attribute Selection: 
* NN = Set I
* NB + K = Set SU ( 11 attributes chosen as important in Moore and Zuev)
* J48 = Set SU
* BNN = Set described in BNN paper

### Table 9: Temporal stability of different classification schemes (3 years)
* True results Train: 1 complement
* True results Test : entry 1
* Delay results Train : Appended Entries 1-10
* Delay results Test: Day 3 results (ftpmodified – Bulk flows relabelled ftp-data, ftp-pasv, ftp-control)
* Attribute Selection: 
* NN = Set I
* NB + K = Set SU ( 11 attributes chosen as important in Moore and Zuev)
* J48 = Set SU
* BNN = Set described in BNN paper

### Figure 11: Spatial Stability of Neural Network
* Get the site data from /anfs/nos1/summer2017/sitelist directory from CL. Otherwise, ask for this from Andrew W. Moore.
* SITE A = SITEA-1, SITEB = SITEA-2, SITEC = SITEA-3, SITED = SITEA-4
* Attributes = Set I
* Steps = 20,000
* Subfigure 1:
* Train = SITEB
* Test = SITEA
* Subfigure 2:
* Train = SITEB
* Test = SITED
* Subfigure 3:
* Train = SITED
* Test = SITEA
* Subfigure 4:
* Train = SITED
* Test = SITEB


### Table 10-12: Spatial Stability of Neural Network, Naive Bayes, C4.5
* Attribute Selection: 
* NN = Set I
* NB + K = Set SU ( 11 attributes chosen as important in Moore and Zuev)
* J48 = Set SU
* BNN = Set described in BNN paper

### Figure 12: Rate of Convergence of Neural Network
* Early dropout, Early dropout rounds set to 3000 steps
* Possible to converge to a local minimum (as using accuracy as convergence measure)
* 1complement shuffled 10 times, to create ten files
* Createdataset.sh used for stratified splits. The last entry was selected.
* Datasets created: 
* Full shuffled 1complement dataset (10 files of roughly 350k flows)
* Split in half. Second split file selected from each shuffled dataset (10 in total)
* Split into six. Sixth split files selected as above.
* Split into ten. Tenth split files selected as above.
* Split into thirty. Thirtieth split files selected as above.
* Split into sixty. Sixtieth split files selected as above.
* Split into one hunred. One hundredth split files selected as above.
* Trained on each of the 70 files above ten times. Average taken when tested on Entry 1. 