# Machine Learning Practical Viva Questions, Answers & Programs

## Experiments 1--8 \| B.E. Information Technology

This document contains exam-oriented viva questions and answers followed
by the Python program for each experiment. The answers use simple
language suitable for practical examinations.

> **Note:** Run the programs in an environment with the required
> libraries installed. Dataset downloads may require an internet
> connection. Outputs can vary slightly with library versions and random
> initialization.

------------------------------------------------------------------------

# Experiment 1: Perceptron Algorithm Using Scikit-learn

## Viva Questions and Answers

**Q1. What is a Perceptron?**\
A Perceptron is a simple artificial neural network used mainly for
binary classification. It calculates a weighted sum of inputs and
applies an activation function to predict a class.

**Q2. What is the Iris dataset?**\
The Iris dataset contains 150 flower records, three species and four
numerical features: sepal length, sepal width, petal length and petal
width.

**Q3. Why does this experiment select only two classes?**\
The basic Perceptron experiment is demonstrated as a binary
classification problem. The code removes class 2 and keeps Setosa and
Versicolor.

**Q4. Why are only two features selected?**\
Two features make it easier to visualize the decision boundary in a
two-dimensional graph.

**Q5. What is the role of `fit()`?**\
`fit()` trains the Perceptron using the training features and their
corresponding labels.

**Q6. What is the role of `predict()`?**\
`predict()` uses the trained model to predict class labels for new input
data.

**Q7. Why is feature scaling used?**\
Feature scaling puts features on comparable scales. It can help the
Perceptron train more effectively.

**Q8. What is `StandardScaler()`?**\
It standardizes features by subtracting the mean and dividing by the
standard deviation.

**Q9. What is `eta0`?**\
`eta0` is the learning-rate parameter that controls the size of weight
updates.

**Q10. What is `max_iter`?**\
It specifies the maximum number of training iterations (passes/epochs)
over the training data.

**Q11. What is a limitation of the Perceptron?**\
A basic Perceptron can only learn a linear decision boundary and does
not converge to a perfect solution for non-linearly separable data.

**Q12. What is a decision boundary?**\
A decision boundary is the line or surface that separates the predicted
classes.

## Python Program

``` python
from sklearn.datasets import load_iris
from sklearn.linear_model import Perceptron
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import accuracy_score
import matplotlib.pyplot as plt
import numpy as np

# Load Iris dataset and select two features
iris = load_iris()
X = iris.data[:, [0, 2]]
y = iris.target

# Keep only two classes: Setosa (0) and Versicolor (1)
X = X[y != 2]
y = y[y != 2]

# Split into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=1, stratify=y
)

# Standardize the features
scaler = StandardScaler()
X_train_std = scaler.fit_transform(X_train)
X_test_std = scaler.transform(X_test)

# Train the Perceptron
model = Perceptron(max_iter=40, eta0=0.1, random_state=1)
model.fit(X_train_std, y_train)

# Predict and evaluate
y_pred = model.predict(X_test_std)
print("Accuracy:", accuracy_score(y_test, y_pred))

# Plot decision boundary
x_min, x_max = X_train_std[:, 0].min() - 1, X_train_std[:, 0].max() + 1
y_min, y_max = X_train_std[:, 1].min() - 1, X_train_std[:, 1].max() + 1
xx, yy = np.meshgrid(
    np.arange(x_min, x_max, 0.02),
    np.arange(y_min, y_max, 0.02)
)
Z = model.predict(np.c_[xx.ravel(), yy.ravel()])
Z = Z.reshape(xx.shape)

plt.contourf(xx, yy, Z, alpha=0.3)
plt.scatter(X_train_std[:, 0], X_train_std[:, 1], c=y_train, marker='o')
plt.scatter(X_test_std[:, 0], X_test_std[:, 1], c=y_test, marker='s')
plt.xlabel("Standardized Sepal Length")
plt.ylabel("Standardized Petal Length")
plt.title("Perceptron Decision Boundary")
plt.show()
```

------------------------------------------------------------------------

# Experiment 2: Logistic Regression on Titanic Dataset

## Viva Questions and Answers

**Q1. What is Logistic Regression?**\
Logistic Regression is a supervised machine learning algorithm used for
classification. It estimates the probability that an input belongs to a
class.

**Q2. Why is Logistic Regression suitable for the Titanic experiment?**\
The target variable `Survived` has two classes: 0 (did not survive) and
1 (survived).

**Q3. What is the sigmoid function?**\
The sigmoid function converts a numerical score into a value between 0
and 1.

**Q4. What is the sigmoid formula?**\
`σ(z) = 1 / (1 + e^(-z))`.

**Q5. What is the target variable in this experiment?**\
`Survived` is the target variable.

**Q6. What are the input features used?**\
`Pclass`, `Sex`, `Age` and `Fare`.

**Q7. Why is the Sex column converted into numbers?**\
Machine learning models require numerical input, so male is mapped to 0
and female to 1.

**Q8. What does `dropna()` do?**\
It removes rows containing missing values in the selected columns.

**Q9. What is a confusion matrix?**\
A confusion matrix compares actual class labels with predicted class
labels and shows correct and incorrect predictions.

**Q10. What is accuracy?**\
Accuracy is the proportion of correct predictions out of all
predictions.

**Q11. What is the difference between Linear Regression and Logistic
Regression?**\
Linear Regression predicts continuous numerical values, whereas Logistic
Regression is used to predict class probabilities and class labels.

**Q12. Can Logistic Regression handle more than two classes?**\
Yes. It can be extended to multiclass classification, although this
experiment uses binary classification.

## Python Program

``` python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, confusion_matrix
import seaborn as sns
import matplotlib.pyplot as plt

# Load Titanic dataset
data = pd.read_csv(
    "https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv"
)

# Select required columns
data = data[['Survived', 'Pclass', 'Sex', 'Age', 'Fare']]

# Remove rows containing missing values
data.dropna(inplace=True)

# Encode categorical Sex column
data['Sex'] = data['Sex'].map({'male': 0, 'female': 1})

# Separate features and target
X = data[['Pclass', 'Sex', 'Age', 'Fare']]
y = data['Survived']

# Split the dataset
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Train Logistic Regression model
model = LogisticRegression()
model.fit(X_train, y_train)

# Predict and calculate accuracy
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print("Accuracy:", accuracy)

# Display confusion matrix
cm = confusion_matrix(y_test, y_pred)
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues')
plt.xlabel('Predicted')
plt.ylabel('Actual')
plt.title('Confusion Matrix')
plt.show()
```

------------------------------------------------------------------------

# Experiment 3: Handling Missing and Categorical Data Using Pandas and Scikit-learn

## Viva Questions and Answers

**Q1. What are missing values?**\
Missing values are data entries that are absent or not recorded in a
dataset.

**Q2. How can missing values be handled?**\
They can be removed or replaced using imputation methods such as mean,
median or mode.

**Q3. What is imputation?**\
Imputation is the process of replacing missing values with estimated or
selected values.

**Q4. When is mean imputation used?**\
Mean imputation is commonly used for numerical data when the mean is a
reasonable representative value and the data is not strongly affected by
outliers.

**Q5. When is median imputation preferred?**\
Median imputation is often preferred for numerical data containing
outliers or skewed distributions.

**Q6. What is mode imputation?**\
Mode imputation replaces missing values with the most frequently
occurring value. It is useful for categorical data.

**Q7. What is categorical data?**\
Categorical data represents groups or labels, such as gender, city or
embarkation port.

**Q8. What is Label Encoding?**\
Label Encoding assigns an integer to each category.

**Q9. What is One-Hot Encoding?**\
One-Hot Encoding creates separate binary columns for categories.

**Q10. What is the difference between Label Encoding and One-Hot
Encoding?**\
Label Encoding represents categories with integer codes. One-Hot
Encoding creates separate 0/1 columns and avoids implying an order
between nominal categories.

**Q11. What does `SimpleImputer` do?**\
`SimpleImputer` from Scikit-learn replaces missing values using a
selected strategy, such as mean or most frequent.

**Q12. What does `pd.get_dummies()` do?**\
It converts categorical columns into one-hot encoded indicator columns.

**Q13. What happens if missing values are ignored?**\
Some algorithms may fail, useful records may be lost, and analysis or
model results may become unreliable.

**Q14. Does the supplied program use Scikit-learn's `OneHotEncoder`?**\
No. Although it imports `OneHotEncoder`, the actual encoding is
performed using Pandas `pd.get_dummies()`.

## Python Program

``` python
import pandas as pd
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder

# Load Titanic dataset
df = pd.read_csv(
    "https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv"
)

print("Initial shape:", df.shape)

# Select required columns
data = df[['Age', 'Sex', 'Embarked', 'Fare']]

print("\nMissing values before handling:")
print(data.isnull().sum())

# Fill missing Age values with mean
imputer = SimpleImputer(strategy='mean')
data.loc[:, 'Age'] = imputer.fit_transform(data[['Age']])[:, 0]

# Fill missing Embarked values with most frequent value (mode)
imputer_mode = SimpleImputer(strategy='most_frequent')
data.loc[:, 'Embarked'] = imputer_mode.fit_transform(
    data[['Embarked']]
)[:, 0]

print("\nMissing values after imputation:")
print(data.isnull().sum())

# One-hot encode categorical columns using Pandas
data_encoded = pd.get_dummies(data, columns=['Sex', 'Embarked'])

print("\nFinal DataFrame after encoding:")
print(data_encoded.head())
```

------------------------------------------------------------------------

# Experiment 4: Principal Component Analysis (PCA) on Smartphone Dataset

## Viva Questions and Answers

**Q1. What is PCA?**\
Principal Component Analysis is an unsupervised dimensionality reduction
technique that transforms original features into a smaller set of new
features called principal components.

**Q2. Why is PCA used?**\
PCA reduces the number of features while retaining as much data variance
as possible.

**Q3. Is PCA supervised or unsupervised?**\
PCA is an unsupervised learning technique because it does not require
target labels.

**Q4. What is a principal component?**\
A principal component is a new feature formed as a linear combination of
the original features.

**Q5. Which principal component captures the maximum variance?**\
The first principal component (PC1) captures the maximum possible
variance.

**Q6. Are principal components correlated?**\
Principal components are orthogonal and therefore uncorrelated in the
transformed dataset.

**Q7. Why is standardization required before PCA?**\
Features with larger numerical scales can dominate PCA. Standardization
puts features on comparable scales.

**Q8. What is explained variance ratio?**\
It indicates the proportion of total variance represented by a principal
component.

**Q9. What is cumulative explained variance?**\
It is the sum of explained variance ratios up to a selected principal
component.

**Q10. What does `PCA(n_components=2)` mean?**\
It reduces the transformed dataset to two principal components.

**Q11. What is the use of `fit_transform()`?**\
It learns the PCA transformation from the data and transforms the data
into principal-component values.

**Q12. What is the use of `np.cumsum()`?**\
It calculates cumulative sums, which are used to calculate cumulative
explained variance.

**Q13. What is dimensionality reduction?**\
It is the process of reducing the number of input features while
preserving useful information.

**Q14. What is a limitation of PCA?**\
PCA can lose information when components are removed, and the new
components may be difficult to interpret.

## Python Program

``` python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA

# Load smartphone dataset
df = pd.read_csv("smartphone_cleaned_data.csv")
print("Dataset Shape:", df.shape)

# Select numerical columns
numeric_df = df.select_dtypes(include=np.number).copy()

# Fill missing values with median
for column in numeric_df.columns:
    numeric_df[column] = numeric_df[column].fillna(
        numeric_df[column].median()
    )

# Standardize data
scaler = StandardScaler()
X_scaled = scaler.fit_transform(numeric_df)

print("Shape of Standardized Data:")
print(X_scaled.shape)

# Apply PCA to all components
pca = PCA()
X_pca = pca.fit_transform(X_scaled)

print("\nOriginal Shape:", X_scaled.shape)
print("PCA Shape:", X_pca.shape)

print("\nExplained Variance Ratio")
for i, variance in enumerate(pca.explained_variance_ratio_, start=1):
    print(f"PC{i}: {variance * 100:.2f}%")

# Calculate cumulative explained variance
cumulative_variance = np.cumsum(pca.explained_variance_ratio_)

print("\nCumulative Explained Variance")
for i, variance in enumerate(cumulative_variance, start=1):
    print(f"PC1 to PC{i}: {variance * 100:.2f}%")

# Reduce data to two principal components
pca_2 = PCA(n_components=2)
X_pca_2 = pca_2.fit_transform(X_scaled)

print("\nTotal Variance Explained by First Two Components:")
print(np.sum(pca_2.explained_variance_ratio_) * 100)

# Create DataFrame for plotting
pca_df = pd.DataFrame(X_pca_2, columns=["PC1", "PC2"])
print("\nFirst Five Records")
print(pca_df.head())

# Visualize PCA results
plt.figure(figsize=(8, 6))
plt.scatter(pca_df["PC1"], pca_df["PC2"], alpha=0.7)
plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")
plt.title("PCA on Smartphone Dataset")
plt.grid(True)
plt.show()
```

------------------------------------------------------------------------

# Experiment 5: Polynomial Regression on California Housing Dataset

## Viva Questions and Answers

**Q1. What is Regression?**\
Regression is a supervised machine learning technique used to predict
continuous numerical values.

**Q2. What is Polynomial Regression?**\
Polynomial Regression models a nonlinear relationship by adding powers
of input features, such as X² and X³.

**Q3. What is the difference between Linear and Polynomial
Regression?**\
Linear Regression models a straight-line relationship. Polynomial
Regression can model curved relationships by adding polynomial terms.

**Q4. Is Polynomial Regression a linear model?**\
It is nonlinear in the original input variable, but linear in its model
coefficients.

**Q5. What is the California Housing dataset?**\
It is a dataset containing California district-level housing information
and a target value representing median house value.

**Q6. Which feature is used in this experiment?**\
The experiment uses `MedInc` (median income) as the input feature.

**Q7. What is the target variable?**\
`MedHouseVal`, renamed as `HouseValue` in the program.

**Q8. What does `PolynomialFeatures(degree=2)` do?**\
It generates polynomial features up to degree 2. For one input feature
X, it creates 1, X and X² by default.

**Q9. What is MSE?**\
Mean Squared Error is the average of squared differences between actual
and predicted values. Lower MSE is generally better.

**Q10. What is RMSE?**\
Root Mean Squared Error is the square root of MSE. It is expressed in
the same units as the target variable.

**Q11. What is R² score?**\
R² measures how much of the variation in the target is explained by the
model. A higher value generally indicates a better fit.

**Q12. What is overfitting?**\
Overfitting occurs when a model learns training data too closely,
including noise, and performs poorly on unseen data.

**Q13. Why do we use `fit_transform()` on training data and
`transform()` on testing data?**\
The transformation is learned from training data and then applied
consistently to testing data, avoiding information leakage.

**Q14. Does the supplied program compare Linear Regression and
Polynomial Regression?**\
No. It fits Polynomial Regression only. A true comparison would also
train a Linear Regression model on the original feature and compare
their test metrics.

## Python Program

``` python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

# Load California Housing dataset
housing = fetch_california_housing()
df = pd.DataFrame(housing.data, columns=housing.feature_names)
df['HouseValue'] = housing.target

# Select input feature and target
X = df[['MedInc']]
y = df['HouseValue']

# Split dataset
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Generate polynomial features
poly = PolynomialFeatures(degree=2)
X_train_poly = poly.fit_transform(X_train)
X_test_poly = poly.transform(X_test)

# Train Linear Regression on polynomial features
model = LinearRegression()
model.fit(X_train_poly, y_train)

# Predict
y_pred = model.predict(X_test_poly)

# Evaluate
mse = mean_squared_error(y_test, y_pred)
rmse = np.sqrt(mse)
r2 = r2_score(y_test, y_pred)

print("Mean Squared Error :", mse)
print("Root Mean Squared Error :", rmse)
print("R2 Score :", r2)

# Plot actual values and polynomial regression curve
plt.figure(figsize=(8, 5))
plt.scatter(X_test, y_test, alpha=0.5, label='Actual Values')

sorted_indices = np.argsort(X_test.values.flatten())

plt.plot(
    X_test.values.flatten()[sorted_indices],
    y_pred[sorted_indices],
    linewidth=2,
    label='Polynomial Regression Curve'
)

plt.xlabel("Median Income")
plt.ylabel("Median House Value")
plt.title("Polynomial Regression on California Housing Dataset")
plt.legend()
plt.show()
```

------------------------------------------------------------------------

# Experiment 6: K-Means Clustering on Iris Dataset

## Viva Questions and Answers

**Q1. What is K-Means clustering?**\
K-Means is an unsupervised machine learning algorithm that groups
similar data points into K clusters.

**Q2. What does K represent?**\
K represents the number of clusters to be created.

**Q3. What is a centroid?**\
A centroid is the centre of a cluster, calculated as the mean of the
points assigned to that cluster.

**Q4. How does K-Means work?**\
It initializes centroids, assigns each point to the nearest centroid,
recalculates centroids and repeats until convergence or a stopping
condition is reached.

**Q5. What is inertia?**\
Inertia is the sum of squared distances between data points and their
assigned cluster centroids. Lower inertia generally means more compact
clusters.

**Q6. How can we choose the optimal K?**\
The Elbow Method plots inertia against different values of K and looks
for the point where the decrease starts slowing down.

**Q7. Is K-Means supervised or unsupervised?**\
It is an unsupervised algorithm because it does not need class labels
during training.

**Q8. What does `labels_` return?**\
It returns the cluster number assigned to each data point.

**Q9. What is the role of `fit(X)`?**\
It trains the K-Means model and performs clustering on the input data.

**Q10. What are the limitations of K-Means?**\
It requires K beforehand, is sensitive to outliers and feature scaling,
and may not work well for irregularly shaped clusters.

**Q11. Does K-Means use the original Iris species labels in this
experiment?**\
No. It uses only the four numerical features. The original labels are
not used for clustering.

**Q12. Why does the graph show only two features when clustering uses
four?**\
The graph is a two-dimensional visualization using sepal length and
sepal width. The model itself is trained using all four features.

## Python Program

``` python
import pandas as pd
from sklearn.datasets import load_iris
from sklearn.cluster import KMeans
import matplotlib.pyplot as plt

# Load dataset
iris = load_iris()
X = iris.data

features = pd.DataFrame(X, columns=iris.feature_names)

# Apply K-Means clustering
kmeans = KMeans(n_clusters=3, random_state=42)
kmeans.fit(X)

labels = kmeans.labels_

# Visualize clusters using first two features
plt.scatter(X[:, 0], X[:, 1], c=labels, cmap='viridis')
plt.xlabel('Sepal Length')
plt.ylabel('Sepal Width')
plt.title('K-Means Clustering (k=3)')
plt.grid(True)
plt.show()

# Print inertia
print("Inertia (Within-Cluster Sum of Squares):", kmeans.inertia_)
```

------------------------------------------------------------------------

# Experiment 7: Random Forest Classifier on Nonlinear Data

## Viva Questions and Answers

**Q1. What is Random Forest?**\
Random Forest is an ensemble learning algorithm that combines multiple
Decision Trees to improve prediction performance.

**Q2. What is ensemble learning?**\
Ensemble learning combines multiple machine learning models to produce a
final prediction.

**Q3. What is bagging?**\
Bagging trains multiple models independently on different bootstrap
samples and combines their predictions.

**Q4. What is the difference between bagging and boosting?**\
Bagging trains models independently, while boosting trains models
sequentially, with later models focusing on errors made by earlier
models.

**Q5. Why is Random Forest less prone to overfitting than a single
Decision Tree?**\
It combines predictions from multiple trees trained on different samples
and feature subsets, reducing the influence of an individual tree.

**Q6. What is `n_estimators`?**\
It specifies the number of decision trees in the Random Forest.

**Q7. What is the Moons dataset?**\
It is a synthetic binary classification dataset containing two
interleaving half-circle shapes.

**Q8. What is nonlinear data?**\
Nonlinear data has a class boundary that cannot be represented properly
by a straight line.

**Q9. What is majority voting?**\
The class receiving the most votes from the decision trees becomes the
final predicted class.

**Q10. What is a decision boundary?**\
A decision boundary is a line or region that separates different
predicted classes.

**Q11. How does Random Forest determine feature importance?**\
It can estimate feature importance by measuring the contribution of
features to impurity reduction across the trees. In Scikit-learn, it is
available through `feature_importances_`.

**Q12. What does `make_moons()` do?**\
It generates a synthetic nonlinear dataset for binary classification.

**Q13. What does `accuracy_score()` do?**\
It calculates the proportion of correct predictions.

**Q14. What is the difference between a Decision Tree and Random
Forest?**\
A Decision Tree uses one tree, whereas Random Forest combines
predictions from multiple trees.

## Python Program

``` python
from sklearn.datasets import make_moons
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
import matplotlib.pyplot as plt
import numpy as np

# Generate nonlinear data
X, y = make_moons(
    n_samples=300, noise=0.25, random_state=42
)

# Split the data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42
)

# Train Random Forest
model = RandomForestClassifier(
    n_estimators=100, random_state=42
)
model.fit(X_train, y_train)

# Predict and evaluate
y_pred = model.predict(X_test)
print("Test Accuracy:", accuracy_score(y_test, y_pred))

# Create grid for decision boundary
h = 0.02
x_min, x_max = X[:, 0].min() - 1, X[:, 0].max() + 1
y_min, y_max = X[:, 1].min() - 1, X[:, 1].max() + 1

xx, yy = np.meshgrid(
    np.arange(x_min, x_max, h),
    np.arange(y_min, y_max, h)
)

# Predict class for each grid point
Z = model.predict(np.c_[xx.ravel(), yy.ravel()])
Z = Z.reshape(xx.shape)

# Plot decision boundary and data points
plt.contourf(xx, yy, Z, alpha=0.4, cmap='coolwarm')
plt.scatter(
    X[:, 0], X[:, 1],
    c=y, edgecolors='k', cmap='coolwarm'
)

plt.title("Random Forest - Moons Data")
plt.xlabel("Feature 1")
plt.ylabel("Feature 2")
plt.grid(True)
plt.show()
```

------------------------------------------------------------------------

# Experiment 8: Neural Network to Classify Handwritten Digits (MNIST)

## Viva Questions and Answers

**Q1. What is an Artificial Neural Network (ANN)?**\
ANN is a machine learning model inspired by the human brain. It learns
patterns through interconnected artificial neurons.

**Q2. What is MNIST?**\
MNIST is a handwritten digit dataset containing 70,000 grayscale images
of digits from 0 to 9.

**Q3. What is the size of each MNIST image?**\
Each image is 28 × 28 pixels.

**Q4. Why do we use the Flatten layer?**\
Flatten converts a 28 × 28 image into a one-dimensional vector
containing 784 values.

**Q5. What is the role of ReLU?**\
ReLU introduces nonlinearity. It returns zero for negative inputs and
the same value for positive inputs.

**Q6. What is the role of Softmax?**\
Softmax converts output scores into probabilities for the 10 digit
classes.

**Q7. Why is normalization important?**\
It scales pixel values from 0--255 to 0--1, helping neural networks
train more effectively.

**Q8. What is one-hot encoding?**\
It converts a class label into a vector where the correct class has
value 1 and all other classes have value 0.

**Q9. Why does the output layer have 10 neurons?**\
Because the dataset contains 10 digit classes, from 0 to 9.

**Q10. What is an epoch?**\
One complete pass through the training dataset.

**Q11. What is batch size?**\
The number of training samples processed before the model updates its
weights.

**Q12. What is the purpose of Adam optimizer?**\
Adam updates neural network weights to reduce the loss function.

**Q13. What is categorical cross-entropy?**\
It is a loss function commonly used for multiclass classification.

**Q14. What is the purpose of `validation_split=0.1`?**\
It reserves 10% of the training data for validation during training.

**Q15. What does `np.argmax()` do?**\
It returns the index of the highest value. Here, it identifies the
predicted digit.

**Q16. What is the difference between ANN and CNN?**\
A basic ANN uses fully connected layers. CNN uses convolutional layers
to learn spatial features and is commonly used for image recognition.

## Python Program

``` python
import numpy as np
import matplotlib.pyplot as plt
from tensorflow.keras.datasets import mnist
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Flatten
from tensorflow.keras.utils import to_categorical

# Load MNIST dataset
(X_train, y_train), (X_test, y_test) = mnist.load_data()

# Normalize pixel values
X_train = X_train / 255.0
X_test = X_test / 255.0

# One-hot encode labels
y_train = to_categorical(y_train, 10)
y_test = to_categorical(y_test, 10)

# Build ANN model
model = Sequential()
model.add(Flatten(input_shape=(28, 28)))
model.add(Dense(128, activation='relu'))
model.add(Dense(10, activation='softmax'))

# Compile model
model.compile(
    optimizer='adam',
    loss='categorical_crossentropy',
    metrics=['accuracy']
)

# Train model
model.fit(
    X_train, y_train,
    epochs=5,
    batch_size=32,
    validation_split=0.1
)

# Evaluate model
loss, accuracy = model.evaluate(X_test, y_test)
print(f'Test Accuracy: {accuracy:.4f}')

# Predict and visualize first test image
predictions = model.predict(X_test)

plt.imshow(X_test[0], cmap='gray')
plt.title(f'Predicted Label: {np.argmax(predictions[0])}')
plt.show()
```

------------------------------------------------------------------------

# Final Quick Revision Sheet

  ----------------------------------------------------------------------------------
  Experiment        Main Algorithm /  Dataset           Important Function
                    Technique                           
  ----------------- ----------------- ----------------- ----------------------------
  1                 Perceptron        Iris              `Perceptron()`

  2                 Logistic          Titanic           `LogisticRegression()`
                    Regression                          

  3                 Imputation and    Titanic           `SimpleImputer()`,
                    Encoding                            `get_dummies()`

  4                 PCA               Smartphone        `PCA()`

  5                 Polynomial        California        `PolynomialFeatures()`
                    Regression        Housing           

  6                 K-Means           Iris              `KMeans()`
                    Clustering                          

  7                 Random Forest     Moons             `RandomForestClassifier()`

  8                 Artificial Neural MNIST             `Sequential()`, `Dense()`
                    Network                             
  ----------------------------------------------------------------------------------

## Important Function Differences

  Function               Purpose
  ---------------------- --------------------------------------------------
  `fit()`                Trains or learns from data
  `predict()`            Predicts outputs
  `transform()`          Applies a learned transformation
  `fit_transform()`      Learns and applies a transformation
  `evaluate()`           Evaluates a trained neural network
  `accuracy_score()`     Calculates classification accuracy
  `score()`              Returns the estimator's default evaluation score
  `train_test_split()`   Splits data into training and testing sets

## Important Concepts to Remember

-   **Classification:** Predicts a category or class.
-   **Regression:** Predicts a continuous numerical value.
-   **Clustering:** Groups similar data points.
-   **Supervised Learning:** Learns from labelled data.
-   **Unsupervised Learning:** Finds patterns without target labels.
-   **Overfitting:** Model performs well on training data but poorly on
    unseen data.
-   **Normalization:** Scales values to a common range.
-   **Standardization:** Transforms features to approximately zero mean
    and unit variance.
-   **Ensemble Learning:** Combines multiple models.
-   **Dimensionality Reduction:** Reduces the number of features.

## Last-Minute Viva Preparation

1.  Know the aim and dataset of every experiment.
2.  Be able to explain every imported library.
3.  Understand the difference between `fit()`, `predict()` and
    `transform()`.
4.  Remember the important parameters and their meanings.
5.  Be able to explain the output and evaluation metric.
6.  Practice writing the main code without looking.
7.  Be ready to explain why a particular algorithm is suitable for its
    dataset.
