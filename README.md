# Text Classification on IMDb Dataset

This projects uses **Python**, with the use of NLP libraries like **NLTK, scikit-learn** to perform Text Classification, using 4 algorithms: **Decision Tree, Random Forest, SVM, CRF**

## Results:

| Algorithm / max_features | 1000 | 2000 | 5000 | 6000 | 10000 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Decision Tree** | 0.729 | 0.731 | 0.7145 | 0.7325 | 0.729 |
| **Random Forest** | 0.8615 | 0.8615 | 0.8615 | 0.8615 | 0.8615 |
| **SVM** | 0.864 | 0.872 | 0.8760 | 0.8695 | 0.8735 |

![Accuracy of algorithms through different max_features](image/image.png)