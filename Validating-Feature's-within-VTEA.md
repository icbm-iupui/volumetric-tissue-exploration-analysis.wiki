# Validating the Analysis Methods used to make new Features

## Validation
Validation for the analysis methods is easily accomplished without ever leaving VTEA. It is performed using the scikit-learn library within Python. Scikit-learn is a machine learning library in Python that is used by many data scientists. The algorithms implemented within scikit-learn are taken to be the ground truth that other machine learning libraries must agree with. Since validation is performed using scikit-learn, only the algorithms that can be found in scikit-learn are able to be validated. 

<a name="analysisList"></a>The following analysis methods can be validated using scikit-learn within VTEA:

* Ward Hierarchical Clustering
* Complete-Link Hierarchical Clustering
* Gaussian Mixture<sup>[*](#gauss)</sup>
* K-means Clustering
* t-SNE

<a name="gauss"></a>
<sub>\* Gaussian Mixture cannot be validated when the number of clusters is selected automatically</sub>
***

## How to Perform Validation
### Setup
Before performing the validation you must ensure that you have the following downloaded and installed:
* Python
* scikit-learn<sup>[+](#pythonLib)<a href="https://scikit-learn.org/stable/" title="scikit-learn release">$</a></sup>
* Numpy<sup>[+](#pythonLib)<a href="https://www.scipy.org/install.html" title="SciPy & NumPy packages">$</a></sup>
* SciPy<sup>[+](#pythonLib)<a href="https://www.scipy.org/install.html" title="SciPy & NumPy packages">$</a></sup>

<a name="pythonLib"></a><sub>\+ All of the python libraries must be installed and setup to be used in the standard environment</sub>

### Validating:
1. Click the "Add Features" button to open the feature menu after performing segmentation on an image.
<img src="images/Add_features.png" width="300" alt="Add Features">

2. Add an analysis method to the feature workflow.
<img src="images/Add_analysis.png" width="300" alt="Add analysis method">

3. Select any of the analysis methods [listed above](#analysisList) that can be validated using scikit-learn.

4. Select all of the options for your analysis method (e.g. amount of clusters, perplexity, iterations, etc.) and press the "Accept Changes" button to confirm your analysis method.
<img src="images/Accept_changes.png" width="300" alt="Accept Changes">

5. If you want to perform validation on the analysis method, right-click on the block for the analysis method and select "Perform validation on this method" so that it has a check-mark next to it.
<img src="images/Validation_menu.png" width="300" alt="Validation Menu">

6. Repeat steps 2-5 until you have added all of the anaylsis methods that you need. Ensure that you have turned on validation for the methods that you need. Then select the "Find Features" button.
<img src="images/Check_validation_menu.png" alt="Check Validation Menu">

7. After the analysis is complete, a file will be output into your current working directory that is titled "XX__validation_file_for_vtea.csv", where 'XX' is the name of the analysis method that was validated.

The file output by the python script will either contain a column of numbers from 0-(n-1) where n is the amount of clusters you selected or multiple columns that give the coordinates of the data in t-SNE space. These files can be compared with the object csv that can be generated from the MicroExplorer window. When validating a clustering method, note that scikit-learn may give a different ordering to the clusters than VTEA does.