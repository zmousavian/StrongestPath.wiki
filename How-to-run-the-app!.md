# App, How To!

1- First of all you need to install the app. Please find installation instructions [here](https://github.com/strpaths/release/wiki#quick-start---demo).

2- After running Cytoscape 3.X, you can find the StrongestPath app in submenu **Apps->StrongestPath**.

3- This app has four tabs **Select Databases** , **Strongest Path** , **Expand** and **Regulatory Path**.

## Select Databases

The users can use the application either with their own data or with default datasets provided along with the app:

![Select Database](https://github.com/zmousavian/StrongestPath/blob/main/Figures/Select%20Database.png)

1- Whenever the user start the application, if the internet connection would be available, the list of supporting species by the application will be updated and the user can easily and quickly access to the all available databases for the selected species by only clicking on the **Download/Update Databases** button. In each run of the application, firstly the built-in databases of the selected species should be loaded in the application by pressing the **Loading Databases** button.

2- The users can access their own data in the application by selecting the annotation file and the network file, and pressing the **Load local databases** button.

* The annotation file should be imported as a _Tab-delimited_ text files which contains at least one column: gene_identifier_1. More types of gene identifiers are optional in this format. Therefore, an annotation file with two columns looks like the following: 
    
    `gene_identifier_1    gene_identifier_2`
   
     `wnt3a    89780`

     `bcl9    607`

* The network file should be imported as a _Tab-delimited_ text files which contains three columns: source, target and confidence_score. The value of confidence_score represents the probability of interaction between source and target which is a value between 0 and 1. Therefore, a network file looks like the following: 
   
     `source	target	confidence_score`

     `wnt3a	bcl9	0.95`

* One row in an annotation table file represents a gene by various types of identifiers. All genes of network should be introduced in rows of this file and each type of gene identifiers can be used for representing genes in the network file.

## Strongest Path

Given two sets of proteins, our goal is to identify the strongest path connecting at least one protein of the **source genes** to one protein of the **target genes**. 

![Strongest Path](https://github.com/zmousavian/StrongestPath/blob/main/Figures/Strongest%20Path.png)

1- A comma-separated list of source genes and target genes can be given as input to the application by entering any accession gene identifier supporting in the application. You could either submit your gene list in the text box or upload a text file that contains list of genes (one gene per line). The later option is proposed if you want to enter too many genes for analysis.

2- By choosing a network type from one of the default types, a list of networks of that type, supporting in the application, is displayed for selection. 

3- Before any search, at least one source gene, one target gene and one network must be selected by the user.

4- The user can find the sub-optimal strongest paths between source and target nodes, by increasing the threshold value defined on the sliding bar. If you set the sliding bar to 0 then only the strongest path, the path with the maximum confidence product will be found and shown. If you set the sliding bar to a greater value, you allow the paths with lower confidences than the strongest path's confidence, to be shown. Basically, the greater the value of the sliding bar, the more paths will be found.

5- By selecting the sparse option, although all proteins that appear on at least one strongest path are displayed, all strongest paths are not displayed, which saves running time and makes the output network sparse.

6- The **Show Strongest Path** button searches for the strongest paths between the source and target nodes in the selected networks, and the output of each selected network is shown in Cytoscape as a separate network.

## Expand

In this section you are able to view the subnetwork of specific genes in the selected databases. Moreover, you could expand the network and add new genes to the network based on the confidence of their connections with the current genes in the network.

### Step 1: Show network

1- Enter genes in the first panel. You could either submit your gene list in the text box or upload a text file that contains list of genes (one gene per line). The later option is proposed if you want to enter too many genes for analysis.

2- Then select the databases in the second panel. Note that if you selected your own database at the first step, this section would be disabled.

3- Click on `Show network`.

![ShowNetwork](https://cloud.githubusercontent.com/assets/6417359/8390941/27d54a16-1cc2-11e5-94f0-33efd579c260.png)

Sample output:

![OutputShowNetwork](https://cloud.githubusercontent.com/assets/6417359/8390945/752ef208-1cc2-11e5-88e9-c47dbcca94c6.png)

### Step 2: Expand network

1- In the third panel, enter the number of new genes that you want to be added to the network.

2- Click on `Expand by confidences`.

![ExpandNetwork](https://cloud.githubusercontent.com/assets/6417359/8391709/0a6a57b8-1ce1-11e5-9b8d-776f5d4a5635.png)

Sample output:

![OutputExpandNetwork](https://cloud.githubusercontent.com/assets/6417359/8391718/3640cc64-1ce1-11e5-9f96-9df381a8cc8a.png)