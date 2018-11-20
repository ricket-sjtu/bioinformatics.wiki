One fundamental task for gene ontology is to retrieve the ontology and to analyze 
the hierarchical structure. GOATOOLS is a python package for conducting such jobs.

## 1. Install `goatools`
```
pip install goatools
```

## Load the OBO file
```
from goatools.obo_parser import GODag
g = GODag("go-basic.obo")
```
The object `g` is a dictionary with key the GO term ID, and the value the `GOTerm` object containing the following 
attributes:
- `GOTerm.name`
- `GOTerm.namespace`
- `GOTerm.parents`
- `GOTerm.children`
- `GOTerm.level`
- `GOTerm.depth`

All these attributes can be accessed using the following approach:
```
for myterm in g.values():
  print(myterm.name)
```

We can also include the following optional attributes:
```
optional_attributes = ["def", "defn", "synonym", "relationship", "xref", "subset", "comment"]
```
so we can include the optional attributes in the `GODag()` constructor:
```
g = GODag("go.obo", optional_attr=["relationship"])
```


Fore more relationship information, please refer to [ontology relationships](http://geneontology.org/page/ontology-relations).

