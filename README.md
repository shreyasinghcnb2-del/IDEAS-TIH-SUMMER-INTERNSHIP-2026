# Unsupervised Learning: PCA and K-Means on Handwritten Digits

Notebook completed during the IDEAS-TIH Spring Internship Program 2026 at the Indian Statistical Institute, Kolkata. The assignment notebook and its questions were created by Koustab Ghosh and Sujoy Kumar Biswas (IDEAS-TIH). I wrote the code that answers each question.

## What the notebook does

- Loads the scikit-learn handwritten digits dataset (1,797 images, 8x8 pixels, 64 features).
- Runs K-Means with 10 clusters on all 64 features and looks at the cluster centres as 8x8 images.
- Reduces the data to 2 dimensions with PCA, then runs K-Means again on the reduced data.
- Maps each cluster to the most common true digit inside it, and uses that to build predicted labels.
- Evaluates the result with accuracy, a confusion matrix and a classification report.

## Results

K-Means on the 2-dimensional PCA data reached about 57% accuracy (0.566). It worked best on digits 0, 4 and 6 (F1 of 0.86, 0.79 and 0.76). Digits 3 and 5 were not recovered: two clusters were mapped to digit 0 and two to digit 8, so no cluster was assigned to 3 or 5.
This shows the limit of clustering on only 2 dimensions with a majority-label mapping. Comparing against clustering on all 64 features would be the next step.

## Run it

Install numpy, scipy and scikit-learn, then open the notebook in Jupyter or Google Colab and run the cells in order.
