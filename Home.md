# Welcome to the TripAdvisor-Hotel-Reviews wiki!

## Import Libraries/Dataset
Import the required libraries and the dataset (use Google Drive if required).
Check the GPU available (recommended- use free GPU provided by Google Colab).
 

## Data Visualization
Print at least two records from each class of the dataset, for a sanity check that labels match the text.
Plot a bar graph of class distribution in the dataset. Each bar depicts the number of records belonging to a particular class in the dataset. 
Any other visualizations that seem appropriate for this problem are encouraged but not necessary, for the points.
Print the shapes of the train and test data.
 

## Data Pre-processing
Need for this Step- Since the models we use cannot accept string inputs or cannot be of the string format. We have to come up with a way of handling this step.
Please use this pre-trained embedding layer https://tfhub.dev/google/nnlm-en-dim128/1 from the TensorFlow hub for this. This link also has a code snippet on how to convert a sentence to a vector. Refer to that for further clarity on this subject.
Bring the train and test data in the required format.
 

## Model Building
Sequential Model layers- Use AT LEAST 3 hidden layers with appropriate input for each. Choose the best number for hidden units and give reasons.
Add L2 regularization to all the layers.
Add one layer of dropout at the appropriate position and give reasons.
Choose the appropriate activation function for all the layers.
Print the model summary.
 

## Model Compilation
Compile the model with the appropriate loss function.
Use an appropriate optimizer. Give reasons for the choice of learning rate and its value.
Use accuracy as a metric.
 

## Model Training
Train the model for an appropriate number of epochs. Print the train and validation accuracy and loss for each epoch. Use the appropriate batch size.
Plot the loss and accuracy history graphs for both the train and validation set. Print the total time taken for training.
 

## Model Evaluation
Print the final train and validate loss and accuracy. Print confusion matrix and classification report for the validation dataset. Analyse and report the best and worst-performing classes.
Print the two most incorrectly classified records for each class in the test dataset.
 

## Hyperparameter Tuning
Build two more models by changing the following hyperparameters one at a time. Write the code for Model Building, Model Compilation, Model Training and Model Evaluation as given in the instructions above for each additional model.

### Regularization: Train a model without regularization
### Dropout: Change the position and value of the dropout layer