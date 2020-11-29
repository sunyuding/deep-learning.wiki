# Practical aspects of Deep Learning
## Train / Dev / Test sets
测试集的主要目的是评估模型的效果，如在单个分类器中，往往在百万级别的数据中，我们选择其中 1000 条数据足以评估单个模型的效果。

If you have 10,000,000 examples, how would you split the train/dev/test set?
100 万数据量：98% / 1% / 1%；
超百万数据量：99.5% / 0.25% / 0.25%（或者99.5% / 0.4% / 0.1%）

## Bias / Variance
应对方法

存在高偏差：
* 扩大网络规模，如添加隐藏层或隐藏单元数目；
* 寻找合适的网络架构，使用更大的 NN 结构；
* 花费更长时间训练。

存在高方差：
* 获取更多的数据；
* 正则化（regularization）；
* 寻找更合适的网络结构。

## Basic Recipe for Machine Learning

![](https://user-images.githubusercontent.com/14886380/29240263-f7c517ca-7f93-11e7-8549-58856e0ed12f.png)

## Regularization
正则化

## Why regularization reduces overfitting?

## Dropout Regularization
Inverted dropout(反向随机失活)

## Understanding Dropout
Why does drop-out(随机失活) work?
Intuition: Can't rely on any one feature, so have to spread out weights.

## Other regularization methods
Data augmentation(数据集扩增)

Early stopping(早终止法)

Orthogonalization(正交化)

## Normalizing(归一化) inputs
Why normalize inputs?

## Vanishing / Exploding gradients
梯度的消失和爆炸

## Weight Initialization for Deep Networks
Increasing the parameter keep_prob from 0.5 to 0.7 will likely cause the following:
* Reducing the regularization effect
* Causing the neural network to end up with a lower training set error

## Numerical approximation of gradients

## Gradient checking

## Gradient Checking Implementation Notes

## Yoshua Bengio interview

https://blog.csdn.net/u013733326/article/details/79847918

# Optimization algorithms

## Mini-batch gradient descent(小批量梯度下降)
### Batch vs. mini-batch gradient descent
Vectorization allows you to efficiently compute on _m_ examples.

epoch(遍历)

## Understanding mini-batch gradient descent
### Choosing your mini-batch size
If small set: use batch gradient descent (m <= 2000)

Make sure mini-batch fit in CPU/GPU memory

## Exponentially weighted averages(指数加权平均)


## Understanding exponentially weighted averages

### Implementing exponentially weighted averages


## Bias correction(偏差修正) in exponentially weighted averages

## Gradient descent with momentum（动量梯度下降法）

## RMSprop(均方根传递)
Root Mean Square prop
On iteration t: compute dw,db on mini-batch

## Adam optimization algorithm
Sdb=β2 * Sdb + (1 − β2) * d * b^2

## Learning rate decay

## The problem of local optima
## Yuanqing Lin interview
# Hyperparameter tuning, Batch Normalization and Programming Frameworks
## Tuning process
## Using an appropriate scale to pick hyperparameters
## Hyperparameters tuning in practice: Pandas vs. Caviar
在训练深度神经网络时，一种情况是有庞大的数据组，但没有许多计算资源或足够的 CPU 和 GPU 的前提下，只能对一个模型进行训练，调试不同的超参数，使得这个模型有最佳的表现。称之为Babysitting one model。另外一种情况是可以对多个模型同时进行训练，每个模型上调试不同的超参数，根据表现情况，选择最佳的模型。称之为Training many models in parallel

## Normalizing activations in a network
Batch Normalization(批量归一化)

## Fitting Batch Norm into a neural network
![](https://gblobscdn.gitbook.com/assets%2F-Le0cHhI0S0DK8pwlrmD%2F-Le0cKOp1vaxoORIi4ak%2F-Le0ceHuKcfTIKiPZevx%2F275import.png?alt=media)

## Why does Batch Norm work?
## Batch Norm at test time
## Softmax Regression
## Training a softmax classifier
## Deep learning frameworks
* Caffe/Caffe2
* CNTK
* DL4J
* Keras
* Lasagne
* mxnet
* PaddlePaddle
* TensorFlow
* Theano
* Torch

Choose deep learning frameworks
* Ease of programming (development and deployment)
* Running speed
* Truly open (open source with good governance) 

## TensorFlow
