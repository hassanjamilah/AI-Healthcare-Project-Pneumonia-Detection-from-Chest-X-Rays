### Project Overview
In this project, you will apply the skills that you have acquired in this 2D medical imaging course to analyze data from the NIH Chest X-ray Dataset and train a CNN to classify a given chest x-ray for the presence or absence of pneumonia. This project will culminate in a model that can predict the presence of pneumonia with human radiologist-level accuracy that can be prepared for submission to the FDA for 510(k) clearance as software as a medical device. As part of the submission preparation, you will formally describe your model, the data that it was trained on, and a validation plan that meets FDA criteria.

You will be provided with the medical images with clinical labels for each image that were extracted from their accompanying radiology reports.

The project will include access to a GPU for fast training of deep learning architecture, as well as access to 112,000 chest x-rays with disease labels acquired from 30,000 patients.

Project Highlight
This project is designed to give you hands-on experience with 2D medical imaging data analysis and preparation of a medical imaging model for regulatory approval.

Upon completion of this project, you would be able to:

recommend appropriate imaging modalities for common clinical applications of 2D medical imaging
perform exploratory data analysis (EDA) on medical imaging data to inform model training and explain model performance
establish the appropriate ‘ground truth’ methodologies for training algorithms to label medical images
extract images from a DICOM dataset
train common CNN architectures to classify 2D medical images
translate outputs of medical imaging models for use by a clinician
plan necessary validations to prepare a medical imaging model for regulatory approval
Project Steps
This project has the following steps.

Exploratory Data Analysis
Building and Training Your Model
Clinical Workflow Integration
FDA Preparation


### Starting the project
Starting the project
For this project, you will work in the Jupyter GPU workspace provided for you. You can also find the notebooks containing the necessary starter code in the workspace.

You may also download all of the files for the project directly from this repo(opens in a new tab). This workspace contains:

EDA.ipynb: This is the file you will be performing the EDA.
Build and train model.ipynb: This is the file you will be building and training your model.
Inference.ipynb: This is the file you will be performing clinical workflow integration.
.dcm files: They are the test files to test the clinical workflow integration.
sample_labels.csv: This is the file that should be used to assess images in the pixel-level.
FDA_Submission_Template.md: This is the template for you to create the FDA submission. Please copy the template into your choice of editor. Finish the documentation, save it as a .pdf file, and upload.
Note: The NIH data for EDA and training is mounted in the Udacity Jupyter GPU workspace provided to you along with the code to load the data. Alternatively, you can download the data from the kaggle website(opens in a new tab) and run it locally. You are STRONGLY recommended to complete the project using the Udacity workspace since the data is huge, and you will need GPU to accelerate the training process.

Detailed instruction for this project is provided in this README(opens in a new tab) file.

### Submitting the project
Evaluation
Your project will be reviewed by a Udacity reviewer against the project rubric(opens in a new tab). Be sure to review this rubric thoroughly and self-evaluate your project before submission. All criteria found in the rubric must be meeting specifications for you to pass.

Submission Files
Following files would be needed for evaluation:

EDA.ipynb notebook file with all questions answered and all code cells executed and displaying output.
Build and train model.ipynb notebook file with all questions answered and all code cells executed and displaying output.
A .h5 or .json file contains your final model architecture.
A .h5 or .json file contains your final model weights.
Inference.ipynb notebook file with all questions answered and all code cells executed and displaying output.
FDA_submission.pdf file with a report that describes the algorithm and performance.
Please upload the FDA_submission.pdf to the workspace and submit your project through the workspace.


### Rubric
Use this project rubric to understand and assess the project criteria.

Exploratory Data Analysis
Criteria	Submission Requirements
The student can create visualizations of the metadata that inform model training

Students create distributions of diseases and comorbidities in their dataset
Students create distributions of basic demographics of the patients who make up their datasets (such as age, gender, patient position,etc.)
Students can use the above distributions to draw conclusions about how they will need to set up their model training
The student can visualize relevant properties of pixel-level data

Students use python’s imshow to visualize medical images during EDA
Students create distributions of intensity values of the pixel-level data within images and compare them both within and across diagnoses
Students use both of these methods of inspecting images to draw meaningful conclusions about what their model will train on
Model Building & Training
Criteria	Submission Requirements
The student creates an appropriate train-test split of the data

Students create a set of training data and a set of validation data that each have the appropriate proportions of positive and negative cases for their intended use (training and validation)
The student implements appropriate data augmentation to their training data

Student implements a class such as ImageDataGenerator from Keras to augment their training data only
Student should not augment testing/validation data
Student uses types of augmentation that are appropriate for medical imaging. There are no required types of augmentation
Students should normalize the imaging data so the model weights do not go to infinity.
The student evaluates the performance of their model using the appropriate statistics

Student monitors the training progress of their model using log loss
Student changes training parameters to avoid overfitting and compares performances of different training paradigms.
Student trains enough epochs until the loss is “stable”
After training, student uses precision, recall, and F1 score to actually evaluate the utility of their model.
Find a threshold to classify if an image is pneumonia or not.
Students should show precision-recall curve and a curve of F1-score vs. threshold
The student can integrate their model with real-world medical imaging data

Student can check DICOM header for image position, image type and body part on ALL .dcm files to check validity for their model using the pydicom python package.
Student can read imaging data in from a .dcm file, preprocess the image and feed it into their model using the pydicom python package.
FDA Description and Validation Plan
Criteria	Submission Requirements
The student can describe the intended population and the clinical impact of their model

Student should provide an intended use statement
Student should point to data from their EDA to describe who their algorithm is indicated for and what the clinical setting is in which their algorithm would be used
Student should describe limitations of their algorithm and how false positives or false negatives might affect a patient
The student can describe how their model was designed and trained

Students provide a flowchart or architecture diagram of their model
Students should describe the DICOM checks they use before sending an image through their algorithm
Students should describe the preprocessing steps they use.
Students should describe the architecture of the classifier
Students should describe augmentation and its parameters used
Students describe the parameters used for training
Students should show the behavior of training and validating loss
Students should describe the performance statistics and threshold used in final validation
The student can describe the dataset used to train the algorithm and how the ground truth was created

Students should provide information for the training set
Students should provide information for the validating set
Students should describe how the ground truth of the NIH dataset is created, the benefit and limitations.
The student describes how they would create a FDA Validation set, ground truth, and what performance metric they would hold their algorithm to for FDA validation of their model.

Students should describe the ideal dataset that they would receive from a clinical partner for their FDA Validation Dataset
Students should describe how they would ideally create ground truth for this FDA Validation Dataset
Students should describe the performance metric and the metic value that they would hold their algorithm to, supported by literature
Suggestions to Make Your Project Stand Out
Create some of your own custom image augmentation (such as different image filtering techniques) rather than solely using those predefined by Keras’ ImageDataGenerator.
Try creating two ‘nested’ models to specifically predict pneumonia. One that predicts pneumonia and/or infiltrates at the top level, and then a second model that specifically predicts pneumonia from the positive cases returned by the first model.
Have your model output a class activation map in addition to a single binary prediction of pneumonia. This map will help a clinician to understand what the model is detecting as probable pneumonia in each image.










