run like this:
`java -jar apt.jar compose <lexicon dir> <... input files>`

for each input file an output directory will be created with a bunch of .apt.gz files in them.

You can convert these to vectors using:

`java -jar apt.jar vectorise my-input-file.conll-composed/*.apt.gz`