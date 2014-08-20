# Overview
[Ensembl Genomes](http://ensemblgenomes.org/) provides a fully featured [REST server](http://rest.ensemblgenomes.org) based on the [codebase](http://github.com/Ensembl/ensembl-rest) provided by our sister project [Ensembl](http://ensembl.org).

Since Ensembl Genomes has different content and use-cases to Ensembl, particularly when dealing with over 15,000 bacterial genomes, the Ensembl Genomes REST server provides some additional endpoints, which are available as plugins in this repository.

# End points
## Ensembl Genomes version
To find the current Ensembl Genomes version, you can use [info/eg_version](http://rest.ensemblgenomes.org/documentation/info/eg_version)

## Genome information discovery
To make life easier when dealing with thousands of genomes from across the taxonomy, Ensembl Genomes provides [ensemblgenomes-api](http://github.com/EnsemblGenomes/ensemblgenomes-api), an auxillary Perl API for genome discovery (described [here](http://ensemblgenomes.org/info/access/eg_api)). The following REST endpoints are provided that expose the functionality of this API:
* 

## Bacterial genome retrieval

## Bacterial family endpoints
