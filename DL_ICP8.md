 ### 1.Use the use case in the class:
### * a.Add moreDense layersto the existing code and check howthe accuracy changes.

* Here initially we import the required libraries
 1. from keras.models import Sequential
 2. from keras.layers.core import Dense, Activation
* Here we load the datasets given and assign variables
 1. from sklearn.model_selection import train_test_split
 2. dataset = pd.read_csv("diabetes.csv").values
* Then we create a model to use for getting output
 1. my_first = Sequential()