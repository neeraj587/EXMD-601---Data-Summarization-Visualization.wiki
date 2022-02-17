# 1. Steps for setting up R in Jupyter-Notebook

* **Step 1:** Create an environment with both Python and R packages. It’ll take a few minutes to create.
<kbd>
  <img style="opacity: 0.6;;" src="https://github.com/neeraj587/EXMD-601---Data-Summarization-Visualization/blob/main/data/1.png" height="400">
</kbd>

* **Step 2:** Once done, you can validate the kernel using search bar at the right top of the env.
<kbd>
  <img style="opacity: 0.4;;" src="https://github.com/neeraj587/EXMD-601---Data-Summarization-Visualization/blob/main/data/2.png" height="100">
</kbd>

* **Step 3:** Select EXMD 601 env and then click on Home icon on the left navigation panel.
<kbd>
  <img style="opacity: 0.6;;" src="https://github.com/neeraj587/EXMD-601---Data-Summarization-Visualization/blob/main/data/3.png" height="400">
</kbd>

Once done, hit the launch button for jupyter-notebook. It’ll open the notebook in your default browser.
<kbd>
  <img style="opacity: 0.6;;" src="https://github.com/neeraj587/EXMD-601---Data-Summarization-Visualization/blob/main/data/4.png" height="400">
</kbd>

* **Step 4:** Once the notebook is open, please select the new at the top right corner and then select R as your file.
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/neeraj587/EXMD-601---Data-Summarization-Visualization/blob/main/data/5.png" height="250">
</kbd>

This will open a jupyter-notebook editor to write your program. You can validate the kernel at the top right corner of the file.
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/neeraj587/EXMD-601---Data-Summarization-Visualization/blob/main/data/6.png" height="250">
</kbd>
* **Step 5:** Please load the ggplot2 library:
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/neeraj587/EXMD-601---Data-Summarization-Visualization/blob/main/data/7.png" height="250">
</kbd>
Now you are good to go for your experiments.

# 2. Steps for the students using Python (plotnine)

plotnine is based on ggplot2. ggplot2 is a data visualization package for the statistical programming language R. ggplot2 is an implementation of grammar of graphics. syntax for plotnine in python and ggplot in R is almost similar. 

* **Step 1:** Open the Anaconda navigator, click the play icon and then select open terminal. 
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/neeraj587/EXMD-601---Data-Summarization-Visualization/blob/main/data/8.png" height="250">
</kbd>

Once done, you may expect to see the following screen:

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/neeraj587/EXMD-601---Data-Summarization-Visualization/blob/main/data/9.png" height="250">
</kbd>
<br>
* **Step 2:**  Use the following commands to install the plotnine and ggplot libraries: 
<kbd>
    conda install -c conda-forge plotnine
</kbd>
<br>
<kbd>
    conda install -c anaconda pandas
</kbd>
<br>
<kbd>
    conda install -c anaconda numpy
</kbd>
<br>
the following package is optional
<br>
<kbd>
    conda install -c anaconda ipywidgets 
</kbd>
<br>
* **Step 3:** Once done, you can validate the packages by using the following code in your python notebook (please follow the steps 4 from  Setup 1 to create a python notebook: do select python instead of R). Hit run and if packages are imported successfully, you are good to go.
<br>
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/neeraj587/EXMD-601---Data-Summarization-Visualization/blob/main/data/10.png" height="250">
</kbd>