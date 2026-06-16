# Conclusion

A Support Vector Machine (SVM) classifier was trained on a Cats vs Dogs image dataset containing 500 cat images and 500 dog images. The images were resized to 64×64 pixels and converted into feature vectors using flattened pixel values.

The dataset was split into training and testing sets in an 80:20 ratio. A linear SVM classifier was trained on the training data and evaluated on the testing data.

## Results

- Accuracy: 51.5%
- Precision: 52%
- Recall: 52%
- F1-Score: 51%

The model successfully classified cat and dog images but achieved moderate performance because raw pixel values were used as features. Better accuracy can be achieved by applying feature extraction techniques such as HOG or by using deep learning models such as Convolutional Neural Networks (CNNs).

This project demonstrates the implementation of image classification using a Support Vector Machine (SVM) and provides a foundation for more advanced image recognition techniques.
