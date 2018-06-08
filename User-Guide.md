# Installation
Download the Github repository and follow the instructions for the dependencies.

# Dependencies
### tensorflow
### python3
# To Run
The pretrained system as a whole is run with the driver.sh script. There are two optional flags: ```--show_original``` which displays the original text side by side with the edited text, and ```--numbered```, which includes line numbers. Once all the installation described above has been done, the following command will run the system:
```
sh driver.sh original_file output_file [--show-original] [--numbered] > your_output_file.rtf
```
If original_file and output_file are not in the working directory, you will need to add the paths from the current directory to their locations.

# To Train a New Model
To train your own model new model, first create a text file with the path to each training file path on a new line, like the following:
```
\path\to\file1.txt
\path\to\file2.txt
```
Make sure each of these files have been aligned with align.py. Do the same for a single dev test file.

Go into the bidirect_enc_dynam_dec.py and change the output CHECKPOINT variable (around line 341) to your desired save location. You may also change EPOCHS, NUM_IN_BATCH, state_size, or embedding_size if you wish. Note that num_layers is not currently used so changing that will not result in any change in the model at the moment. 

Run the following command to train your model. NOTE IT MAY TAKE A DAY OR SO TO TRAIN DEPENDING ON HOW MANY TRAINING FILES YOU INPUT AND THE NUMBER OF EPOCHS YOU TRAIN FOR.
```
python bidirect_enc_dynam_dec.py train_paths_file dev_test_file
```
This will train the model and save it to your desired save folder.

Go into run_pretrained_BE-DD.py and change CHECKPOINT and vocab_idx_file to the appropriate locations that you declared in bidirect_enc_dynam_dec.py. You can now use driver.sh to run future test data on your trained model!

Future work will include a configuration file to modify training and checkpoint parameters to reduce code changing and duplication.