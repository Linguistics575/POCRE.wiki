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
This code started out as Jimmy Bruno's wer.py (https://github.com/Linguistics575/575_OCR), which produces this alignment but is mainly meant to calculate word error rates. This adaptation of wer.py isolates the alignment task but align.py still contains remnants of Jimmy's original code that are probably not best suited for this new purpose. But it does work in its current form.

### Neural Models, Training...

### show_changes.py
This module takes an original_file argument and compares the text in that file to an edited text it reads from stdin, using the same alignment technique as align.py to find differences between the files. It prints the edited text, with words which differ from the original file or which the original file does not contain in bold red font, and words which appear in the original but not the edited text inside square brackets, also in bold red. This formatting is done with rtf markup tags.

The comparison step happens per line, so it is assumed that the original and edited text correspond on the line level. This is true automatically when the original text was the input to the neural network and the edited text is the network's output, which is the case for which this module is designed.

# Issues
### Command line interface
Currently the only way to run this system is via the command line. We would eventually like all of the code to be hosted on a server and accessible by http calls to make it easier for non-technically experienced users to run it.

### show_changes.py
OCR systems often produce non-English or unusual characters in their output, so they're often present in the output of show_changes. The rtf format that show_changes produces doesn't display them correctly. I think the solution would be to specify a Unicode encoding for the RTF file, but at present I don't know how to or whether that's possible. -GP

### align.py
It's possible the last line of each file is being cut off? -GP