### 1. Ploting the loss and accuracy for both training data and validation data using the history object in the source code

* Imported the required docs from keras and matplot libraries
```
from keras.datasets import mnist
import matplotlib.pyplot as plt

```
* load the image data from the given lib 
```
(train_images,train_labels),(test_images, test_labels) = mnist.load_data()
```
* display the first image in the training data given
```
plt.imshow(train_images[0,:,:],cmap='orange')
```
* now process the data by converting the each image of shape 28*28 to 784 dimensional which will be fed to the network as a single feature
```
dimData = np.prod(train_images.shape[1:])
train_data = train_images.reshape(train_images.shape[0],dimData)
```
* convert data to float and scale values between 0 and 1
```
train_data = train_data.astype('float')
test_data = test_data.astype('float')
```
* now scale the data
```
train_data /=255.0
test_data /=255.0
```
* after scaling the data , create the network
```
model.add(Dense(512, activation='relu'))
model.add(Dense(10, activation='softmax'))
```
* find the models and keys which are used in this
```
model.add(Dense(512, activation='relu'))
model.add(Dense(10, activation='softmax'))
print(history.history.keys())
```
* summarize history for accuracy
```
plt.plot(history.history['accuracy'])
plt.plot(history.history['val_accuracy'])
plt.title('model_accuracy')
plt.ylabel('accuracy')
plt.xlabel('epoch')
plt.legend(['train', 'test'], loc='lower right')
plt.show()
```
* now summarize the history for loss
```
plt.plot(history.history['loss'])
plt.plot(history.history['val_loss'])
plt.title('model_loss')
plt.ylabel('loss')
plt.xlabel('epoch')
plt.legend(['train', 'test'], loc='lower left')
plt.show()
```

### 2.Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image.

* In this , we will do the same method as above program till the creating network with models. but we wont find out the keys here.
* After creating network with relu and softmax , now we test accuracy and loss.
```
model.compile(optimizer='rmsprop', loss='categorical_crossentropy', metrics=['accuracy'])
history = model.fit(train_data, train_labels_one_hot, batch_size=256, epochs=5, verbose=1,validation_data=(test_data, test_labels_one_hot))
```
* Now take an image and reshape
```
image_index = 77
plt.imshow(test_data[image_index].reshape(28, 28),cmap='YlOrRd')
```
* predict the accuracy and loss for selected image
```
pred = model.predict(test_data[image_index].reshape(1,784))
print("Predicted digit:",pred.argmax())
```

### 3. We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens.

* In this same process till scaling the data, then change of program begins from creating network with models.
* previously we used models 'relu' and 'softmax'
```
model.add(Dense(512, activation='relu'))
model.add(Dense(10, activation='softmax'))
```
* now it asked in question to change the models to tanh and sigmoid
```
model.add(Dense(512, activation='tanh'))
model.add(Dense(10, activation='sigmoid'))
```
* Then follow the same process of predicting accuracy and loss
```
plt.plot(history.history['accuracy'])
plt.plot(history.history['loss'])
```

### 4. Run the same code without scaling the images and check the performance?

* follow the same procedure as above program except scaling process.
* here just remove the scaling method from the program and run same code.
```
train_data /=255.0
test_data /=255.0
```
* without scaling also we may similar response as we are not using high valued images
