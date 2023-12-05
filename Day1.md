# discriminative modelling VS generated modelling 

Under classification problems as an example, discriminative modelling happens when we tries to model P(Y|X=x), where Y is a class label. This is discriminative as the problem is merely given the data and candidates labels, we tries to find the probability distribution for P(Y|X) to assign any observed X to a label with highest probability. Classic examples of discriminative models are logistic regression, LDA, random forest, and neural net. In practice, the problem can be given the raw text from an email (X), what's the probability that such email is a scam-mail(Y = {scam, not scam})? 

However, generated modelling tend to model P(X,Y), which is in general a more challenging question, as the prior probability P(x) or P(y) can be hard to find, or even just to give a reasonable assumptions on it's distribution. However, if one could successfully found P(x,y), then for a Y = scam, we can actually generate what the raw-text can be based on the joint probability distributions, which is a reason why it's called generated modelling. Classic examples can be native bayes, Markov modelling etc etc. 

# Regulations 

From a general perspective, any additional term added to the loss function that does not depend on the data is a regularisers. The main purpose lies in reducing the model variances, to avoid model learns too aggressively from the training data which is usually small compares to its feature space. However in some cases regulariser indeed reduce the bias by improving the optimisation process, so it really depend on the contexts.

From bayesian perspective, the regulariser is prior knowledge about the parameters. 
From numerical perspective, the regulariser makes underdetermined problems well-determined.
From optimisation perspective, the regulariser make the loss landscape easier to search. 
 
# Local models and global models

In general, local models studies the unknown instance based on it's neighbours in the feature space, where global models is based on the whole training set. Some key differences include local model usually consumes more training data while global model don't, and local models are more vulnerable to the curse the dimensionalities. The positive side of local model is that it's more flexible, generally works well if the training set is reasonable large. 

