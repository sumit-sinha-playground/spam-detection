# Spam Detection

This repository contains a simple machine learning project for classifying text messages as either spam or not spam. The model is built and trained using Python within a Jupyter Notebook. It relies on [naive bayes classifier](https://www.youtube.com/watch?v=O2L2Uv9pdDA) to idetify the type of message.

The training dataset is available in the `data` folder. It has 5700 samples and 4000 samples are used as training set.

---

## Repository Contents

* **`train.ipynb`**: The main Jupyter Notebook file containing all the code for data loading, preprocessing, model training, and evaluation.
* **`spam_dataset.csv`**: The dataset used for this project, consisting of 1000 text messages labeled as spam or not spam.
* **`.gitignore`**: A standard file to ignore certain files and folders from being tracked by Git.

---

## How to Run the Code

Follow these steps to get a local copy of the project up and running on your machine.

### Prerequisites

* Python 3.x
* Git

### Setup

1.  **Clone the repository:**
    ```sh
    git clone [https://github.com/sumit-sinha-playground/spam-detection.git](https://github.com/sumit-sinha-playground/spam-detection.git)
    cd spam-detection
    ```

2.  **Install dependencies:**
    The project relies on common data science libraries. You can install them using `pip`.
    ```sh
    pip install numpy pandas jupyter
    ```
    *Note: It is recommended to use a virtual environment to manage dependencies.*

3.  **Run the Jupyter Notebook:**
    Start the Jupyter Notebook server in your terminal.
    ```sh
    jupyter notebook
    ```
    Your browser will open to the Jupyter interface. From there, navigate to and open the `spam_detection.ipynb` file to view and run the code.

---

## Dataset

The `spam_dataset.csv` file is a small dataset with 1000 rows. It contains two columns:
* **`label`**: A numerical value (0 for non-spam, 1 for spam).
* **`text`**: The message content, used as the feature for the model.

---

## Technologies Used

* Python
* NumPy
* Pandas
* Jupyter Notebook
