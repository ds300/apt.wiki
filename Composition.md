# Composition

Run like this:
```
java -jar apt.jar compose <lexicon dir> <... input files> -vectors -compact -threads 4
```

For each input file an output directory will be created with a bunch of .apt.gz files in them. If the optional `-vectors` switch is used, 
the composed APTs will also be converted to vectors (`*apt.vec.gz`). You can convert to vectors at some other time using:

```
java -jar apt.jar composed-vectors <lexicon dir> my-input-file.conll-composed/*.apt.gz -compact
```