# Purpose

Convert APTs into a vector form so they can be:

 - looked at easily
 - fed into other distributional semantic toolkics that expect vectors as input
 
## Usage
To convert run

```
java -jar path/to/apt.jar vectors path/to/lexicon output_file.gz <optional arguments>
```

Note if the name of the output file ends in `.gz` the output will be compressed. The format is:

```
entry <tab> feature <tab> <count> <tab> feature <tab> <count> ...
```

for example

```
see/V	:i/LS	6.0	:see/V	199.0	:in/CONJ	5.0	:sign/V	1.0 dep»mod»arg:man/N	1.0
papers/N	:make/V	5.0	:he/PRON	5.0	:papers/N	14.0
towards/CONJ	:in/CONJ	4.0	:make/V	4.0	:the/DET	5.0	:towards/CONJ	14.0
```

## Optional command line flags:

 - `-normalise`: normalise counts so that they add up to one for each entry
 - `-compact`: replace features with an integer identifier. This reduced the size of the output file, but makes it harder to inspect your vectors. Should not affect the latter stages of the pipeline.

 
Example of a normalised vector representation:

```
see/V	:i/LS	0.001986755	:see/V	0.06589404	:in/CONJ	0.0016556291	:sign/V	3.3112583E-4
papers/N	:make/V	0.029239766	:he/PRON	0.029239766	:papers/N	0.081871346
towards/CONJ	:in/CONJ	0.01843318	:make/V	0.01843318	:the/DET	0.023041476
```
 
Example of a compact vector representation:

```
see/V	:0	6.0	:3	199.0	:5	5.0	:10	1.0	:14	1.0
papers/N	:8	5.0	:9	5.0	:12	14.0
towards/CONJ	:5	4.0	:8	4.0	:14	5.0	:31	14.0
```