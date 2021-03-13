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