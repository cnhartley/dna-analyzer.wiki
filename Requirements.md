The requirements for the system and for any intended users of this software.

## Functionalities
Defines the main functionalities of the application and provides details on what they do.
* Load a nucleotide sequence from a user selected file. This file loader/parser is standalone module of which other modules for different file formats may be used.
* Allow users to load additional plug-ins and modules through a preferences dialog; these additions may be turned on or off at anytime from the preferences dialog as well.
* Additional modules can perform computation and analysis on nucleotide sequences loaded into the application. These modules must extend a modules class object and be located in the modules folder. The folders contents are automatically loaded once the application has started. Any modules/plug-ins that does not extend the appropriate class object will not load and the user is prompted with a message displaying the error.

## Interface Requirements
The main user interaction requirements for how the program may be used.

### Command-line parameters:
* Optional parameter to set the default file loader/parser module for input files.
* Optional parameter(s) specifying one or two input files containing nucleotide sequences based on the default input file loader/parser.
* Optional reset preferences to default flag, which unloads all non-standard modules and sets preferential data to their corresponding default values.

### Graphical User Interface (GUI):
* Select whether to have two sequences visible or only a single sequence contained in the applications frame.
* Nucleotide sequence panel:
  * Button to select the input file containing the nucleotide sequence found within the sequence display panel.
  * Visual representation of the entire nucleotide sequence
  * An expanded view of a highlighted portion from the full sequence, user selected, providing more details. These details include; the nucleotides within the region, the complement mRNA sequence, the corresponding codon sets per every three nucleotides in each of the three frame shifts, and the amino acid sequences from each start to stop codon pair visible within the highlighted section.
  * Extended tooltips for each of the visual components found within the nucleotide sequence. These tooltip provide further details to the nucleotides, codon sets, amino acids, and proteins when the user clicks.
* Menu bar:
  * Input file selection
  * Close an opened nucleotide sequence
  * Close all sequences, if multiple are viewed
  * Exit the application
  * Generate a report of the selected input sequence
  * Generate a report of the comparison between two input sequences
  * Generate a PAM score for two input sequences
  * View one sequence or two in the applications window
  * Help for any content within the application

## Outside Requirements
> The main non-functional requirements for the program; such as performance, hardware/software needs, privacy, and security.

After some initial research and project planning, this software requires several resources; since, the project has moved to a web-based application for multiple devices. Thus, a computer system to act as a web-accessible server with Apache 2.4 and MySQL database installed. These will provide the HTML5 and CSS3 web application pages to connected users. The server will need to be able to run the central DNA Analyzer server program for handling new sequences and performing any comparisons requested by the users.

The software itself will not require much memory until a nucleotide sequence is loaded. Since some DNA sequences may be very long, 670 billion nucleotide base pairs, the application utilizes bit packing to compress the amount of memory actually required to hold the full sequences. More details on the method and implementation of the sequence packing is contained in the Methods section.

## Evaluation
The evaluation criteria for the above requirements for how an evaluator may determine that the implementation of software meets the proposed requirements.

***

[Home](https://github.com/cnhartley/dna-analyzer/wiki/Home)
| [Project Overview](https://github.com/cnhartley/dna-analyzer/wiki/Project-Overview)
| [Background](https://github.com/cnhartley/dna-analyzer/wiki/Background)
| [System and User Requirements](https://github.com/cnhartley/dna-analyzer/wiki/Requirements)
| [Experiments](https://github.com/cnhartley/dna-analyzer/wiki/Experiments)
| [Tentative Schedule](https://github.com/cnhartley/dna-analyzer/wiki/Schedule)  
_**author:** Christopher N. Hartley, **advisor:** Prof. Franz J. Kurfess_