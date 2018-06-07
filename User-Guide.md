# Installation
# Dependencies
### tensorflow
### python3
# To Run
The system as a whole is run with the driver.sh script. There are two optional flags: ```--show_original``` which displays the original text side by side with the edited text, and ```--numbered```, which includes line numbers. Once all the installation described above has been done, the following command will run the system:
```
sh driver.sh original_file output_file [--show-original] [--numbered] > your_output_file.rtf
```
If original_file and output_file are not in the working directory, you will need to add the paths from the current directory to their locations.

Future work will include a configuration file to modify training parameters.