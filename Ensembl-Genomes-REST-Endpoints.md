# Overview
[Ensembl Genomes](http://ensemblgenomes.org/) provides a fully featured [REST server](http://rest.ensemblgenomes.org) based on the [codebase](http://github.com/Ensembl/ensembl-rest) provided by our sister project [Ensembl](http://ensembl.org).

Since Ensembl Genomes has different content and use-cases to Ensembl, particularly when dealing with over 15,000 bacterial genomes, the Ensembl Genomes REST server provides some additional endpoints, which are available as plugins in this repository.

# End points
## Ensembl Genomes version
To find the current Ensembl Genomes version, you can use [info/eg_version](http://rest.ensemblgenomes.org/documentation/info/eg_version)

## Genome information discovery
To make life easier when dealing with thousands of genomes from across the taxonomy, Ensembl Genomes provides [ensemblgenomes-api](http://github.com/EnsemblGenomes/ensemblgenomes-api), an auxillary Perl API for genome discovery (described [here](http://ensemblgenomes.org/info/access/eg_api)). The following REST endpoints are provided that expose the functionality of this API:
* [GET info/genomes/:name](http://rest.ensemblgenomes.org/documentation/info/info_genome) - Find information about a given genome
* [GET info/genomes](http://rest.ensemblgenomes.org/documentation/info/info_genomes) - Find information about all genomes. Response may be very large.
* [GET info/genomes/accession](http://rest.ensemblgenomes.org/documentation/info/info_genomes_accession) - Find information about genomes containing a specified INSDC accession
* [GET info/genomes/assembly](http://rest.ensemblgenomes.org/documentation/info/info_genomes_assembly) - Find information about a genome with a specified assembly
* [GET info/divisions](http://rest.ensemblgenomes.org/documentation/info/info_divisions) - Get list of all Ensembl divisions for which information is available
* [GET info/genomes/division](http://rest.ensemblgenomes.org/documentation/info/info_genomes_division) - Find information about all genomes in a given division. May be large for Ensembl Bacteria.
* [GET info/genomes/taxonomy](http://rest.ensemblgenomes.org/documentation/info/info_genomes_taxonomy) - Find information about all genomes beneath a given node of the taxonomy (includes Ensembl and Ensembl Genomes)

## Bacterial genome retrieval

## Bacterial family endpoints
