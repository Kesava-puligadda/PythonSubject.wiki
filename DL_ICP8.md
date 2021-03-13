 ### 1.Use the use case in the class:
### * A. Add more Dense layers to the existing code and check how the accuracy changes.

* Here initially we import the required libraries , took given data sets like 'diabetes.csv'. 
 ```
from keras.models import Sequential
from keras.layers.core import Dense, Activation
```

* Then we load the datasets given and assign variables
 ```
from sklearn.model_selection import train_test_split
dataset = pd.read_csv("diabetes.csv").values
```
* Then we create a model to use for getting output
 ```
my_first = Sequential()
``` 
* Now we start adding dense layers to the code. we can the layers depends on the our requirement.
```
my_first_nn.add(Dense(61)) 
```
* Then compile all the layers together by adding them to the existing code to check the accuracy
```
my_first_nn.compile(loss='binary_crossentropy')
```
* Finally we print the result in print function.
```
print(my_first_nn.summary())
print(my_first_nn.evaluate(X_test, Y_test))
```

### 2. Change the data source to Breast Cancer dataset available in the source code folder and make required changes. Report accuracy of the model.

* Now in this program, we will change the data source from diabetes data to breast cancer data and check the accuracy rate
so first we will start with importing required lib files.
```
from sklearn.preprocessing import LabelEncoder
```
* after importing the required lib files, we will take given data such as breast cancer data.
```
dataset1 = pd.read_csv('breastcancer.csv')
```
* then again we take variables and assign them data sets like x-data, Y-data, X-train, Y-train
```
X_train1, X_test1, Y_train1, Y_test1 = train_test_split (X, Y, test_size=0.4, random_state=0)
```
* Now same way we add dense layers to the above data and code one by one.
```
my_first_nn1.add(Dense(27)) 
```
* then we compile the layers and print the result
```
my_first_nn_fitted1 = my_first_nn1.fit(X_train1, Y_train1, epochs=100,initial_epoch=0)
print(my_first_nn1.evaluate(X_test1, Y_test1))
```

### 3.Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).
* Now in this program, we will normalize the data source from breast cancer data and check the accuracy rate
so first we will start with importing required lib files.

```
from sklearn.preprocessing import StandardScaler
```
* Normalize the data and provide the data as input to the selected model.
```
X=dataset1.iloc[:,2:31].values
Y=dataset1.iloc[:,1].values
labelencoder_Y = LabelEncoder()
Y= labelencoder_Y.fit_transform(Y)
```
* Create the model to use on the data
```
my_first_nn1 = Sequential()
```
* Now add the dense layer to the above code 
```
my_first_nn1.add(Dense(25)) 
my_first_nn1.add(Dense(1, activation='sigmoid'))
```
* Finally we compile the with all the data and added layers and print the output
```
my_first_nn_fitted1 = my_first_nn1.fit(X_train1, Y_train1, epochs=100,initial_epoch=0)
print(my_first_nn1.summary())
```