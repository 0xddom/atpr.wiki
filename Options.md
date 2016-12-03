This tool has three different running modes. All the modes require the path where the file/s to analyze will be found (-p path). It can be a file or a directory.

##Entity extractor (-c entities)

This mode extracts all the entities within a file or a directory. The output is an XML file that contains all the entities within its context classified in 4 different classes.

* Location

_`<wi num="2" entity="LUG">Africa</wi>`_

* Person

_`<wi num="1" entity="PERS">José</wi>`_

* Organization

_`<wi num="12" entity="ORG">Wikipedia</wi>`_

* Misc

_`<wi num="8" entity="O">mínima</wi>`_

This output could contain repeat words.

##Wordlist generator (-c dictionary)

This mode can generate a wordlist with the words extracted before. The output is a CSV file with one word per line and it correspondent entity class.

`LUG;Africa`

`PER;José`

`ORG;Wikipedia`

`OTROS;mínima`

This output quits all repeat words.

##Wordlist checker (-c match)

The last mode allows as to show the extracted entities within each document and locate if one of those entities are part of a wordlist.

The output is a CSV file with the following format:

_`/home/juan/Hackaton/documents/1.pdf;Quijote;1;ORG;/home/juan/Hackaton/dict/quijote.dict`_
_`/home/juan/Hackaton/documents/1.pdf;Mancha2;1;OTROS;/home/juan/Hackaton/dict/quijote.dict`_
_`/home/juan/Hackaton/documents/1.pdf;Quijana;1;ORG;/home/juan/Hackaton/dict/quijote.dict`_

_`INPUTFILE;ENTITY;N_OCURRENCES;WORDLIST`_

An extra file with the wordlist is needed to run this option (-d wordlist).

##Parser (-c parse)

Parse text and show s-expression with the sentences (where entities appear) analysed.

Output example of the s-expression:

_`(ROOT (sentence (grup.verb (vmii000 estaba) (sp (prep (sp000 con)) (sn (grup.nom (np00000 Bernardo))) (prep (sp000 del)))) (S (participi (aq0000 Carpio)))))`_

The output is a CSV file with the following format:

TODO

##Output (-o output)

Allow to redirect the output to a file. If this option is missing, the output will be redirected to STDOUT.

##Verbose (-v)

Prints extra information to standard output.
