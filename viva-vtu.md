Welcome to the Machine-Learning-Laboratory-21AIL66- wiki!
Here is a simplified list of viva questions and answers based on Tom Mitchell's "Machine Learning" (1st Edition, McGraw Hill Education, 2017):

### Viva Questions

1. **What is machine learning?**
   - **Answer**: Machine learning is a field of artificial intelligence that focuses on creating algorithms that allow computers to learn from and make decisions based on data.

2. **Define supervised learning.**
   - **Answer**: Supervised learning involves training a model on labeled data, where the input comes with corresponding correct outputs, so the model learns to predict the output for new inputs.

3. **Define unsupervised learning.**
   - **Answer**: Unsupervised learning involves training a model on data without labeled responses. The model tries to find hidden patterns or groupings in the data.

4. **Define semi-supervised learning.**
   - **Answer**: Semi-supervised learning uses both labeled and unlabeled data to improve learning efficiency. It leverages a small amount of labeled data with a larger pool of unlabeled data.

5. **Define reinforcement learning.**
   - **Answer**: Reinforcement learning is a type of learning where an agent learns to make decisions by performing actions and receiving rewards or penalties. The goal is to maximize cumulative rewards.

6. **What do you mean by hypotheses?**
   - **Answer**: A hypothesis is a model or function that makes predictions based on input data. It is tested and adjusted based on how well it performs with the training data.

7. **What is classification?**
   - **Answer**: Classification is a type of supervised learning where the goal is to assign input data into predefined categories based on its features.

8. **What is clustering?**
   - **Answer**: Clustering is an unsupervised learning technique that groups similar data points together into clusters, so that data points within a cluster are more similar to each other than to those in other clusters.

9. **Define precision, accuracy, and recall.**
   - **Answer**:
     - **Precision**: The ratio of true positive predictions to the total number of positive predictions made by the model.
     - **Accuracy**: The ratio of correctly predicted instances (both true positives and true negatives) to the total number of instances.
     - **Recall**: The ratio of true positive predictions to the total number of actual positive instances.

10. **Define entropy.**
    - **Answer**: Entropy measures the amount of uncertainty or disorder in a dataset. In decision trees, it helps determine how well a feature splits the data into different classes.

11. **Define regression.**
    - **Answer**: Regression is a type of supervised learning where the goal is to predict a continuous output variable based on input features.

12. **How is KNN different from K-means clustering?**
    - **Answer**: K-Nearest Neighbors (KNN) is a supervised algorithm used for classification or regression based on the closest training examples. K-means clustering is an unsupervised algorithm used to partition data into clusters.

13. **What is concept learning?**
    - **Answer**: Concept learning involves learning a general rule or concept that can classify examples into categories based on their attributes.

14. **Define specific boundary and general boundary.**
    - **Answer**: 
      - **Specific Boundary**: The most precise boundary that separates positive examples from negative ones.
      - **General Boundary**: The broadest boundary that includes all positive examples and excludes negative ones.

15. **Define target function.**
    - **Answer**: The target function is the function that the learning algorithm aims to approximate, mapping input features to the desired output.

16. **Define decision tree.**
    - **Answer**: A decision tree is a model that uses a tree-like structure to make decisions based on input features. Each node represents a decision based on a feature, and branches lead to further decisions or outcomes.

17. **What is ANN?**
    - **Answer**: ANN stands for Artificial Neural Network, a machine learning model inspired by the human brain, consisting of layers of interconnected nodes (neurons) that process data.

18. **Explain gradient descent approximation.**
    - **Answer**: Gradient descent is an optimization method that adjusts model parameters to minimize the error by moving in the direction of the steepest decrease in the loss function.

19. **State Bayes' theorem.**
    - **Answer**: Bayes' theorem calculates the probability of an event based on prior knowledge of related events. It is expressed as:
      \[
      P(A|B) = \frac{P(B|A) \cdot P(A)}{P(B)}
      \]
      where \(P(A|B)\) is the probability of A given B, \(P(B|A)\) is the probability of B given A, \(P(A)\) is the probability of A, and \(P(B)\) is the probability of B.

20. **Define Bayesian belief networks.**
    - **Answer**: Bayesian belief networks are probabilistic graphical models that represent relationships among variables using directed acyclic graphs (DAGs) to model dependencies and perform inference.

21. **Differentiate hard and soft clustering.**
    - **Answer**: 
      - **Hard Clustering**: Each data point is assigned to exactly one cluster. For example, K-means clustering.
      - **Soft Clustering**: Each data point can belong to multiple clusters with varying degrees of membership. For example, Gaussian Mixture Models.

22. **Define variance.**
    - **Answer**: Variance measures how much the data points in a dataset differ from the mean. It reflects the spread or dispersion of the data.

23. **What is inductive machine learning?**
    - **Answer**: Inductive machine learning involves learning general rules or patterns from specific training examples and applying these rules to new, unseen examples.

24. **Why is the K-nearest neighbor algorithm considered a lazy learning algorithm?**
    - **Answer**: K-nearest neighbor (KNN) is considered lazy because it does not build a model during training. Instead, it stores the training data and performs computations during prediction by comparing new instances to the stored data.

25. **Why is Naïve Bayes considered naïve?**
    - **Answer**: Naïve Bayes is considered naïve because it assumes that features are independent given the class label, which is often not the case in real-world data.

26. **Mention classification algorithms.**
    - **Answer**: Classification algorithms include:
      - K-Nearest Neighbors (KNN)
      - Decision Trees
      - Support Vector Machines (SVM)
      - Naïve Bayes
      - Logistic Regression

27. **Define pruning.**
    - **Answer**: Pruning in decision trees involves removing branches that do not contribute significantly to the model's accuracy to reduce complexity and prevent overfitting.

28. **Differentiate clustering and classification.**
    - **Answer**: 
      - **Clustering**: An unsupervised learning task that groups data into clusters based on similarity without predefined labels.
      - **Classification**: A supervised learning task where the goal is to assign data to predefined classes.

29. **Mention clustering algorithms.**
    - **Answer**: Clustering algorithms include:
      - K-Means Clustering
      - Hierarchical Clustering
      - DBSCAN (Density-Based Spatial Clustering of Applications with Noise)
      - Gaussian Mixture Models

30. **Define bias.**
    - **Answer**: Bias in machine learning refers to the error introduced by approximating a real-world problem with a simplified model, leading to systematic inaccuracies in predictions.

