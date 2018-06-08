I found it necessary to use many supplementary materials besides the [Tensorflow Python API](https://www.tensorflow.org/api_docs/). I recommend using the API only to understand and explore specific methods and classes. Be aware of what version of Tensorflow you have installed as the API changes frequently and significantly. The tutorials I used are listed below for future developers:

Initial guides:
- [LSTM by Example using TensorFlow (Towards Datascience)](https://towardsdatascience.com/lstm-by-example-using-tensorflow-feb0c1968537)
- [Recurrent Neural Networks in Tensorflow II (R2RT)](https://r2rt.com/recurrent-neural-networks-in-tensorflow-ii.html)
- [RNNs in Tensorflow, a Practical Guide and Undocumented Features](http://www.wildml.com/2016/08/rnns-in-tensorflow-a-practical-guide-and-undocumented-features/)
- [Aymericdamien's Tensorflow-Examples Github](https://github.com/aymericdamien/TensorFlow-Examples/tree/master/examples/3_NeuralNetworks) 

I found the R2RT code the easiest to understand, so I started from that one. Stanford's Deep Learning course lectures is also available on [Youtube](https://www.youtube.com/playlist?list=PL3FW7Lu3i5Jsnh1rnUwq_TcylNr7EkRe6). This explanation of [Epochs vs. Batch Size vs. Iterations](https://towardsdatascience.com/epoch-vs-iterations-vs-batch-size-4dfb9c7ce9c9) was also helpful to understand before starting to code up the training methods.

The Tensorflow [Dataset class](https://towardsdatascience.com/how-to-use-dataset-in-tensorflow-c758ef9e4428) is useful for making batches from the data, as well as other preprocessing methods. Check your version's API.

[Ematvey's seq2seq tutorial](https://github.com/ematvey/tensorflow-seq2seq-tutorials/blob/master/2-seq2seq-advanced.ipynb) was the best reference for me in developing the encoder part of the model, but I simplified the decoder part by just using the tf.nn.dynamic_lstm class rather than the tf.nn.raw_rnn, which didn't work for me.

I developed the run_pretrained_BE-DD.py code from this [CV-Tricks tutorial](http://cv-tricks.com/tensorflow-tutorial/save-restore-tensorflow-models-quick-complete-tutorial/). Make sure this works BEFORE training a full model!
