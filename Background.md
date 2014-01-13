This section provides some background and research for the topic already conducted to identify a starting place to pick up from for this project.

## Existing Tools
Current existing systems that perform similar tasks or use related technologies of this project topic.

## Main Methods
Details identifying the main methods for this project.

### Data and Memory
* **Bit Packing** - While computers contain more and more memory, DNA sequences are extremely long. One of the largest DNA sequences contains roughly 670 billion base pairs belonging to _Polychaos dubium_. Thus, this application will use bit packing to compress the nucleotide bases into as small of memory as possible. Since both DNA and RNA only contain four different nucleotides, only two bits are required per nucleotide. For 32-bit integers, 16 nucleotides can be stored in each memory block, and for 64-bit systems, 32 nucleotides can be stored, as opposed to only one nucleotide per integer. Therefore, the 670 billion base pair sequence would still require 42 gigabytes of memory on 32-bit systems and 21 gigabytes of memory on 64-bit systems. This is an extreme case of a top end memory requirement. However, the human genome is roughly 3.2 billion base pairs; resulting in 200 megabytes on a 32-bit system and only 100 megabytes of memory on a 64-bit system.
* **Bit Masking** – With the use of bit packing, this application will also take advantage of bit mask pertaining to the codon sets. Since codon sets are comprised of three nucleotides and the nucleotides packed into bits, the codon value holds the 2-bit nucleotide code packed together and stored in a hash table. This allows and bit reader to read in 6-bits at a time from the nucleotide sequence and directly lookup their corresponding codon amino acid. 

### Graphical Interface
* **Buffered Images** – Since there are many computational intensive processes in reading, analyzing, and storing nucleotide sequences, all graphical visualization for the sequences utilize the [BufferedImage](http://docs.oracle.com/javase/7/docs/api/java/awt/image/BufferedImage.html) class in Java. This allows the program to generate them once from the raw sequence and then just repaint the buffered image when the component requires repainting or updating.

## Technologies and Tools Required
The programming language for this project is in Java to achieve platform independence and limit compiling for different systems, specifically, Java SE JDK JavaSE-1.7 ([download here](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)).

***

[Home](https://github.com/cnhartley/dna-analyzer/wiki/Home)
| [Project Overview](https://github.com/cnhartley/dna-analyzer/wiki/Project-Overview)
| [Background](https://github.com/cnhartley/dna-analyzer/wiki/Background)
| [System and User Requirements](https://github.com/cnhartley/dna-analyzer/wiki/Requirements)
| [Experiments](https://github.com/cnhartley/dna-analyzer/wiki/Experiments)
| [Tentative Schedule](https://github.com/cnhartley/dna-analyzer/wiki/Schedule)  
_**author:** Christopher N. Hartley, **adviser:** Prof. Franz J. Kurfess_