---
title: "Bio3D Tutorial"
author: "Rita Giordano"
output: pdf_document
---

## Bio3D

This is an R package to analyse protein structure, sequence and trajectory. For more details on using Bio3D please see <http://thegrantlab.org/bio3d/index.php>.

Load bio3d library

```{r bio3d}
library("bio3d")
```

Read a pdb file.

```{r read.pdb}
pdb<-read.pdb("Files/1MNZ_refmac1_highR.pdb")
```

Use the function 'atom.select' to select the C-aplha of your chain.
```{r atom.select}
calpha<-atom.select(pdb,"calpha")
```

Before to write your new pdb in a new file, use the function trim.pdb(), which will create a new pdb object based on the C-alpha.
```{r trim}
calpha_pdb<-trim.pdb(pdb,calpha)
```

Now output your new pdb object to a file using the function write.pdb()
```{r write.pdb}
write.pdb(calpha_pdb, file="Files/calpha_1MNZ.pdb")
```


Calculate the torsion angle
```{r torsion}
tor<-torsion.pdb(pdb)
```

Plot the Ramachandran plot
```{r tor, echo=TRUE}
plot(tor$phi,tor$psi, xlab="phi",ylab="phi")
```

Plot of B-factor values for C-alpha atoms
```{r bfactor}
plot.bio3d(pdb$atom[pdb$calpha, "b"], ylab="B-factor", type="b", col="darkblue")
```

Read protein sequence.
NOTE: Before use the function read.fasta rename your file as "sequence_name.fa"

```{r read.fasta}
seq <-read.fasta("Files/1MNZ_A.fa")
```

Or you can read the protein sequence directly from the pdb using the function pdbseq()
```{r pdbseq}
seq_pdb <- pdbseq(pdb)
```