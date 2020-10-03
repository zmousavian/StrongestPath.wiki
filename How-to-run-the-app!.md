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

The user can discover a network containing the interactions between a list of input genes and then expand this network by adding a number of close neighbours to the network based on the confidence score of their interactions with the current genes in the network.

![Expand](https://github.com/zmousavian/StrongestPath/blob/main/Figures/Expand.png)

1- You can either submit a comma-separated list of genes in the text box or upload a text file that contains list of genes (one gene per line). The later option is proposed if you want to enter too many genes for analysis.

2- After choosing the network type, a list of loaded networks in the application, is given for selection.

3- The **Show Network** button searches for a network of interactions among input genes based on the interactions reported in the selected databases. If the user select more than one database, the network associated with each database is shown in Cytoscape separately. 

4- Each of the output networks can be expanded by a number of close neighbours by clicking the **Expand Network** button.

## Regulatory Path

In order to answer whether there is any activator/inhibitor regulatory path between source genes, encoding transcription factors, and target genes, the user can use the Regulatory Path panel.

![Regulatory Path](https://github.com/zmousavian/StrongestPath/blob/main/Figures/Regulatory%20Path.png)

1- Source and target genes can be inputted to the application as same as the Strongest Path panel. 

2- Currently, only TRRUST database is available in the application for finding regulatory paths, but more databases would be added to the application in future. TRRUST is an experimentally validated database containing human TF-target links with mode of regulation information. 

3- After pressing the **Show Regulatory Path** button, the application computes the regulatory paths with the selected mode of regulation between source and target genes, based on the available information in the TRRUST database.

