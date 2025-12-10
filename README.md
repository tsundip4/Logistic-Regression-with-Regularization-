This mini-project is a simple, hands-on look at how logistic regression works under the hood. I have used google colab for easy set up.
 Instead of using scikit-learn, I built the model myself — the sigmoid function, the cost function, the gradients, and the full gradient descent loop.
I used two features from the Breast Cancer dataset (mean radius and mean texture) so I could easily plot the data and draw the decision boundary on a 2D graph.
The final plot shows two things:
the real data points, and
the line that the model learned to separate the classes
Because I only used two raw features, the separation isn’t perfect — but that’s the point.
 It clearly shows how logistic regression tries to draw the best straight line it can, and why scaling and more features matter in real-world models.
This project helped me understand logistic regression visually and intuitively, by seeing the math come to life on a simple plot.
