# Day-1
## discriminative modelling VS generated modelling 

Under classification problems as an example, discriminative modelling happens when we tries to model P(Y|X=x), where Y is a class label. This is discriminative as the problem is merely given the data and candidates labels, we tries to find the probability distribution for P(Y|X) to assign any observed X to a label with highest probability. Classic examples of discriminative models are logistic regression, LDA, random forest, and neural net. In practice, the problem can be given the raw text from an email (X), what's the probability that such email is a scam-mail(Y = {scam, not scam})? 

However, generated modelling tend to model P(X,Y), which is in general a more challenging question, as the prior probability P(x) or P(y) can be hard to find, or even just to give a reasonable assumptions on it's distribution. However, if one could successfully found P(x,y), then for a Y = scam, we can actually generate what the raw-text can be based on the joint probability distributions, which is a reason why it's called generated modelling. Classic examples can be native bayes, Markov modelling etc etc. 


## Regulations 

From a general perspective, any additional term added to the loss function that does not depend on the data is a regularisers. The main purpose lies in reducing the model variances, to avoid model learns too aggressively from the training data which is usually small compares to its feature space. However in some cases regulariser indeed reduce the bias by improving the optimisation process, so it really depend on the contexts.

From bayesian perspective, the regulariser is prior knowledge about the parameters. 
From numerical perspective, the regulariser makes underdetermined problems well-determined.
From optimisation perspective, the regulariser make the loss landscape easier to search. 
 
## Local models and global models

In general, local models studies the unknown instance based on it's neighbours in the feature space, where global models is based on the whole training set. Some key differences include local model usually consumes more training data while global model don't, and local models are more vulnerable to the curse the dimensionalities. The positive side of local model is that it's more flexible, generally works well if the training set is reasonable large. 

# Day-2
## Optimisation 
Optimisation is a popular field of study in mathematics, which is also the heart of any Machine learning models. In short, optimisation in machine learning representing finding the best estimator, or best estimate of some parameters based on the data, in respect to a Loss function, one could easily tell that the data itself and the Loss function are playing a definite role in optimisation process.  With a strong assumption that data and loss function are valid and static, we also have some common challenges. 

Mathematically there're two types of optimisation algorithms, direct optimisation and estimation based optimisation. Direct optimisation are mathematics problems that we could directly solve and find the optimal solution, sometimes even unique. For example, in OLS we shall have solution of a least square modelling to be beta = (X^tX)^-1X^ty, which is an estimator of unknown parameter beta, or in PCA, the coefficient are just Eigen matrix of the covariance matrix of X. The positive aspect of direct optimisation is clear, it is solvable, provable, and most likely the global optimal solution, and yes people loves it. The negative aspect is also clear, just like finding an estimator in general from an infinite function space, people put constraints on the parameters as pre-defined assumptions to arrow the scope of searchable field. However, any assumptions made have a trade-off, it stops the model from generalising well to complicated dataset. Thus, estimation based optimisation is way more valid while dealing with complex datas, the most representative algorithms is called gradient descent. And we'll discuss optimisation challenges based on this methods. 


### Loss surface 
The loss surface of a neural net is not possible to visualise, however with some clever tricks introduced in paper 'Visualising the loss landscape of neural nets', most neural net have some ugly loss surface that's probably a nightmare for gradient descent. Which contains countless plateau, local optimal and even worse, the saddle point, where such point is local -mi for some dimension but local max for some other dimension. 

### Is steepest direction is Best choice?
Of course not, but based on the idea of Newton's method, we might average all the directions, where opposite directions cancels out and left with agreed direction, in theory, will be faster. This idea is called Momentum. 

### What about learning rate?
Big learning rate leads to overshoot, which happens often from first few steps where the starting point might be quite far apart from the target, leading us with a big gradient, or even worse, the overall magnitude of the gradient can change significantly over the optimisation process, make it hard to tune. The idea, if normalise out the magnitude of the gradient along each dimension, it's called RSMProp. Where, Adam, is a combination of both momentum and RMSProp. 

### Stochastic optimisation 
Gradient descent is indeed intuitive, but computational expensive, as each updates on gradient we need to uses the whole sample. Based on statistical theory, sample mean is an unbiased estimate of population mean, which potentially means if we break the raw training data into B-fraction, the average of those fraction is indeed also a unbiased estimate. But with some extra notes, as randomly selecting B samples can consumes a lots of computer memories, we actually randomly shuffle the training sample and pick the first k elements to be one fraction. After we loop through the whole training instance once, we'll call it one epoch. 

### Tuning
In general, parameters are tuned on the training sample, but hyper parameters are tuned on validation loss, although some people disagree with it. 
