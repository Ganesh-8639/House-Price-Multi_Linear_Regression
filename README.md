# House Price Prediction Using Machine Learning

## About the Project

This project is about predicting house prices using Machine Learning. I used Linear Regression to train a model that predicts the estimated price of a house based on details such as bedrooms, bathrooms, living area, location, and other property features.

I also built a simple web application using Flask where users can enter the house details and get a predicted price.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Flask
- HTML and CSS
- Pickle

## Features Used

The model takes the following 14 inputs:

1. Bedrooms
2. Bathrooms
3. Living Area (sqft)
4. Lot Area (sqft)
5. Floors
6. Waterfront
7. View
8. Condition
9. Area Above Ground (sqft)
10. Basement Area (sqft)
11. Year Built
12. Year Renovated
13. City
14. Country

## How I Built It

Here is the process I followed while building this project:

1. Loaded the housing dataset using Pandas.
2. Explored the data to understand the available columns and values.
3. Prepared the data for training.
4. Converted city and country names into numerical values.
5. Separated the input features and target price.
6. Split the dataset into training and testing data.
7. Trained a Linear Regression model using Scikit-learn.
8. Saved the trained model using Pickle.
9. Created a Flask application to connect the model with the website.
10. Designed an HTML page to collect house details and display the predicted price.

## Project Structure

```text
House-Price-Prediction/
│
├── app.py
├── House_prediciton.pkl
├── templates/
│   └── index.html
├── README.md
└── requirements.txt
```

## How to Run

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Open the project folder**

```bash
cd House-Price-Prediction
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

**4. Run the application**

```bash
python app.py
```

**5. Open the application**

Go to the following address in your browser:

```text
http://127.0.0.1:5000/
```

Enter the required house details and click the prediction button to see the estimated house price.

## What I Learned

While working on this project, I got practical experience with:

- Working with a housing dataset using Pandas.
- Handling categorical values and converting them into numbers.
- Understanding how Linear Regression works.
- Splitting data into training and testing sets.
- Training and saving a Machine Learning model.
- Using a trained model inside a Flask application.
- Connecting a Python backend with an HTML page.

## Future Improvements

- Try other Machine Learning algorithms and compare their results.
- Improve the model's prediction performance.
- Add visualizations to understand the housing data.
- Make the website more interactive and user-friendly.


---

If you find this project useful, feel free to explore the repository!# House-Price-Multi_Linear_Regression
