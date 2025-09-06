# Basic to Intermediate Level Questions in Python

## Question 1 (basic level): Find common elements in two lists 

Let's say, you are given two lists as follows:

`[1, '3', 10, 5, 9]` and `[10, '1', 3, 7, 9, 11]`. Then the common element between two lists are `10` and `9`. Write a program to put the common numbers into a new list. And, finally print all the common elements. 

## Question 2 (basic level): Adding numbers from two files (matrix format)

You are given two files: `m1.tsv` and `m2.tsv`. Write a program to add these numbers as you would for two matrices.

Tell what will be the time and space complexity for this? 

## Question 3 (basic level): Find duplicate numbers from a list

You are given a list of elements, you have to find elements with more than one count in the list. Write a program for this. 

## Question 4 (intermediate level): Multi-line fasta to single-line fasta

Fasta file format is shown below. Many times, it is annoying to find sequences of interest because of fix-width format, i.e., if 60 character fix-width file is there then only except the header (starting with >) of the sequence each line will have 60 characters. So, if a sequence is of width 600, then it would be written in 10 lines. Your goal is convert this format to a format with header in a single line followed by its sequence in a single line.

Example input:

```
>this is a long sequence
GTTCTACTTGCGGACGGATCGTAACCGAACTGGCCCGGATCTTTCATCCTCATGTAGAT
GCACAAAAGGTTCATCTAATAGTACTACCTCTTCTACTCGC
>this is okay
GGTTCATCTAATAGTACTACCTCTTCTACTCGC 

```

If you search for TAGATGC, you will not find that in a single line because of the boundary issue. 

Output: 

```
>this is a long sequence
GTTCTACTTGCGGACGGATCGTAACCGAACTGGCCCGGATCTTTCATCCTCATGTAGATGCACAAAAGGTTCATCTAATAGTACTACCTCTTCTACTCGC
>this is okay
GGTTCATCTAATAGTACTACCTCTTCTACTCGC 

```

