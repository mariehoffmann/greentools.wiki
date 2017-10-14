# Welcome to the greentools wiki!

Greentools is a script collection to automate time consuming tasks Biologists or Ecologists encounter when studying species diversity with NGS methods. Searching for metabarcodes or PCR primers that cover and distinguish at the same time taxonomically diverse species are two of them. 

## Apps
### In Silico PCR
The polymerase chain reaction (PCR) is a method to amplify a short DNA sequence in vitro, such that a sequence reader can distinguish them from background noise and output the basepairs. The resulting sequences may then be matched against a reference database to allow an identification. If a candidate species could not be identified, it is still open whether it was indeed not present in the mixture or the PCR did not work. A frequent reason for a failing PCR, esp. on a species mixture, is the primer-template mismatch, i.e. one or both primer sequences bind insufficiently.

The PCR itself is a costly and also error-prone task, knowing in advance which species could be seen theoretically and which not, is a huge advantage.
The script apps/in_silico_PCR.py together with a configuration file (example here: config/in_silico_PCR_config.py) takes as input a set of forward and reverse primers and outputs all species from a list of candidate species (given by their database accession numbers) for which the primers match sufficiently enough and produce a transcript of reasonable length. More primer and transcript constraints can be given in the accompanying configuration file. 

### primer and marker search

## Utilities

The utilities subsume minor tools for data transformation or extraction. 
