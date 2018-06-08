# Components
### align.py
This program compares a reference file to a hypothesis file, determines an approximate alignment of the text in chunks of about 80 characters, and prints the alignment to stdout in a format suitable for using as training data for the neural network:

```
reference_line_1
hypothesis_line_1

reference_line_2
hypothesis_line_2

...
```
This code started out as Jimmy Bruno's wer.py (https://github.com/Linguistics575/575_OCR), which produces this alignment but is mainly meant to calculate word error rates. align.py isolates the alignment task but still contains remnants of Jimmy's original code that are probably not best suited for this new purpose. But it does work in its current form.

### Neural Models
#### bidirect_enc_dynam_dec.py
This module takes in two arguments. The first is a text file that contains a list of training file paths, with each training file path on a separate line. The second is a single test file for providing an initial dev test calculation on the trained neural net. The module assumes that both the training and the test files have already been run through align.py.

The module reads in all of the text provided in the training data and separates the lines into input and target output data. For each file, the length of the longest line in each file is printed out for debugging purposes. The length of any future test data may not be longer than this number. All of the lines are padded with 0's to match the length of the longest line to form an even matrix for the neural net. Both the input and the target output data is then used to build two dictionaries, one to map the characters to integers and a second to map the integers back to characters. These dictionaries are printed to a json file and saved with the pretrained model.

The module then builds the neural net graph in Tensorflow. The architecture is a general seq2seq model with a bidirectional encoder and an LSTM decoder. The loss in the training steps is calculated with Tensorflow's sparse softmax cross entropy function. Note that the variable scope declarations are ABSOLUTELY NECESSARY for rebuilding the model at test time. At this point, the model trains over the training data 1000 times in batches of 100 instances. The module prints out the time it takes to build the graph, the training loss for each epoch, and the time it takes to train the model. For the provided pretrained model, the training time was approximately 24 hours. 

The trained model is then saved to the "pretrained/bidirectENC_dynamDEC/5-25-2018" folder with the dictionaries. In evaluating the given test file, the module again reads in the data, throwing en error if the test data has longer lines than the training data, converts the characters to integers using the premade dictionaries and pads the lines with zeros. The input in run through the trained model, and the output is converted back to characters (without the padding) and compared to the target output. The predicted output is then printed out.

#### run_pretrained_BE-DD.py
This module runs a single input test file through the pretrained model saved at "neural_model/pretrained/bidirectENC_dynamDEC/". Note that any characters in the test file that weren't seen at training time will cause the module to throw an error. The module reloads the saved Tensorflow graph the the save folder. The predicted output is then printed out. 

#### bidirect_lstm.py
This code was an initial implementation of Tensorflow's bidirectional LSTM class. It takes in one file as training data and a second file as test data. Note that this module requires that the input line and the target output line are aligned BY CHARACTER. Unequal lines will cause the module to throw an error. The neural net makes direct predictions on each character rather than encoding and decoding the input, but otherwise the implementation is similar to bidirect_enc_dynam_dec.py. 

#### run_pretrained_bidirectLSTM.py
This code was an initial implementation of reloading a saved Tensorflow bidirectional LSTM. The module rebuilds the architecture of the graph from bidirect_lstm.py and then reloads the saved checkpoint in "pretrained/bidirect_lstm/5-16-2018". Note that this method did NOT work with the encoder decoder model for unknown reasons, so this implementation was set aside.

### show_changes.py
This module takes an original_file argument and compares the text in that file to an edited text it reads from stdin, using the same alignment technique as align.py to find differences between the files. It prints the edited text, with words which differ from the original file or which the original file does not contain in bold red font, and words which appear in the original but not the edited text inside square brackets, also in bold red. This formatting is done with rtf markup tags.

The comparison step happens per line, so it is assumed that the original and edited text correspond on the line level. This is true automatically when the original text was the input to the neural network and the edited text is the network's output, which is the case for which this module is designed.

# Issues
### Command line interface
Currently the only way to run this system is via the command line. We would eventually like all of the code to be hosted on a server and accessible by http calls to make it easier for non-technically experienced users to run it.

### show_changes.py
OCR systems often produce non-English or unusual characters in their output, so such characters are often present in the output of show_changes. The rtf format that show_changes produces doesn't display them correctly. I think the solution would be to specify a Unicode encoding for the RTF file, but at present I don't know how to or whether that's possible. -GP

### align.py
Sometimes the last line of each file doesn't get printed. Hope to fix in the near future. -GP

### bidirect_enc_dynam_dec.py
A lot of the parameters of model training, such as the number of training iterations, the number of additional edits permitted in the output, the batch size, the state size, the embedding size, the learning rate, and the location of the saved model, are currently hardcoded in the file. Future work will include making this information an argument in the model call, perhaps as a configuration file. 

The neural architecture currently does not have many state of the art features, such as attention modules or hidden layers. These are for future work. 

The calculation of the character error rate on the dev test file is also currently not due to mishandling of the line differences. This was mostly for debugging, as the evaluation module provides more accurate metrics.

### run_pretrained_BE-DD.py
As with bidirect_enc_dynam_dec.py, the parameters are hardcoded into the file. Future work will include this information in the saved folder. 

Any characters that were not seen training data cannot be processed with the pretrained model. Future work will include changing the training code to replace rare characters with an <UNK> to handle this out of vocabulary items at test time.

### bidirect_lstm.py and run_pretrained_bidirectLSTM.py
These implementations will not be maintained and are provided only for seeing the variation in Tensorflow.