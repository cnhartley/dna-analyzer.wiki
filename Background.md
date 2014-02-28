Since this project deals directly with genetics and bioinformatics, there is a huge amount of biology, and more specifically microbiology, background required to understand the biomimicry this software models. For the sake of not making this an in depth lesson in microbiology, this background section only discusses the primary compounds and processes relevant to this project as illustrated in Image 1a:

![DNA transcription, translation, to protein folding](http://publications.nigms.nih.gov/structlife/images/ch1_fold.jpg)
**Image 1a** - Overview of the full process from DNA through transcription, to translation, to amino acids, to the finish proteins. [1, <http://publications.nigms.nih.gov/structlife/ch1_fold.htm>]

### DNA and RNA
Deoxyribonucleic acid (DNA) and ribonucleic acid (RNA) are stands comprised of nucleotides. The nucleotide units contain a sugar, phosphate group and a nitrogenous base. These macromolecules contain the genetic information, genes, to code for sequences of amino acids during protein synthesis.
RNA is a single long strand of nucleotide bases consisting of adenine (A), guanine (G), cytosine (C), and uracil (U). Typically, RNA is the primary genetic material in eukaryotes; however, it is also present when cell replication occurs during the transcription and translation processes.
For DNA, two strands of nucleotide bases twist into a helical structure. The nitrogenous bases of DNA differ from RNA only with respect to uracil replaced by thymine (T) in DNA molecules. DNA is found in most prokaryotes containing their genetic material.
### Transcription
The process of transcription involves copying specific sections of the original DNA into messenger RNA (mRNA) strands. The transcription begins at sets of three nucleotide sequences, called start codons or promoter regions, and ends once a terminator codon is reached. These three nucleotide codons are various amino acids. The actual sequence created is a complement to the antisense strand that was transcribed; that is, A become U, T become A, C becomes G, and G becomes C. Note that since this new strand is RNA, it does not have thymine (T) but instead contains uracil (U). This process occurs within the cells nucleus.
### Translation
The process of translation occurs when the mRNA strands, created from the transcription process, are decoded into the finished proteins. The actual order of the mRNA sequence helps to define the folding of the protein molecule; however, there are several other factors which determine the truly finish protein that are outside of the scope for this project. In eukaryotes, this process takes place within the endoplasmic reticulum outside of the cells nucleus.
### Amino Acids
Amino acids are organic compounds comprised of carboxylic acid (-COOH) and amine (-NH2) groups and specific side-chains, known as the R group, which identify the amino acids [3]. There are about 500 amino acids; however, this project will focus on the 21 amino acids found in eukaryotes. These 21 amino acids follow [2]:

1. Alanine - A (Ala)
2. Arginine - R (Arg)
3. Asparagine - N (Asn)
4. Aspartic acid - D (Asp)
5. Cysteine - C (Cys)
6. Glutamic acid - E (Glu)
7. Glutamine - Q (Gln)
8. Glycine - G (Gly)
9. Histidine - H (His)
10. Isoleucine - I (Ile)
11. Leucine - L (Leu)
12. Lysine - K (Lys)
13. Methionine - M (Met) - _start codon_
14. Phenylalanine - F (Phe)
15. Proline - P (Pro)
16. Selenocysteine - U (Sec) - _stop codon_
17. Serine - S (Ser)
18. Threonine - T (Thr)
19. Tryptophan - W (Trp)
20. Tyrsine - Y (Tyr)
21. Valine - V (Val)

When these amino acids chain together they form various proteins based on the order of the amino acids. This order is defined by the mRNA sequence processed during translation.
### Proteins
Proteins are long chains of amino acids folded and wrapped together. These macromolecules perform a variety of functions within organisms including; catalyzation, transportation of molecules, DNA replication, and stimuli. A protein's activity is based on its structure, how it is folded, which is thought to be a product of the amino acid sequence that makes up the protein. However, the folding of the proteins from knowing the amino acid sequence is still in research and one this project shall not attempt to tackle. [1]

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