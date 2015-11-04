# Composition

Run like this:
```
java -jar apt.jar compose <lexicon dir> <... input files> -vectors -compact
```

For each input file (has to be in "APT compatible conll" format) an output directory will be created with a bunch of .apt.gz files in them. If the optional `-vectors` switch is used, 
the composed APTs will also be converted to vectors (`*apt.vec.gz`). You can convert to vectors at some other time using:

```
java -jar apt.jar composed-vectors <lexicon dir> my-input-file.conll-composed/*.apt.gz -compact
```

## Extra arguments

 - `-threads 4` : number of composer threads
 - `-skip-trees` : if true, composed APTs will not be serialised. The only output will be vectors.
 - `-compact` : do not resolve paths, but write just indices instead (see [Generating Vectors] (./Vectors))