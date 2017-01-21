# Mock Data Generator for MACg
The purpose of the mock data generator is to generate data according to my model of gene coverage from metagenomes.

### Input
1. Genome classes table (see [example_genome_classes_table.txt](https://github.com/ShaiberAlon/MACg/blob/master/tests/sandbox/example_genome_classes_table.txt) for an example ).
2. Number of mock metagenomes.

### Output
A table with the coverage values of mock genes in mock metagenomes (row titles are gene id’s and column titles are sample id’s (see [test_output.txt](https://raw.githubusercontent.com/ShaiberAlon/MACg/master/tests/sandbox/test_output_transposed.txt) for an example output).

# How the data is generated
I will describe the steps that are taken in order to create the mock data.
## Assigning genes to groups
A gene_group_table is generated, in which, for each gene_callers_id, the group_callers_id, class_id, and copy_number are specified. The groups are used later to determine the abundance of these genes in each metagenome. 
The non-taxon-specific classes are divided to groups of genes, the genome_classes_table specified how many groups are in each one of these classes. The assignment of genes to groups (i.e. how many genes are in each group) is done stochastically, so that the total number of genes in a classes (the sum of the genes in all the groups that belong to the class) is equal to the number that is specified in the genome_classes_table. Each group has at least 1 gene in it.
For class ids 0, 1, 2, and 3 (see table xxx for more details about the classes), all there is only one group per class (* I will probably change it so there is just one group for all of these *). In a future version I might divide the class 3 (Taxon-specific accessory genes) to groups of genes that co-appear.
Alternatively, this step could be skipped by supplying a gene_group_table (not implemented right now, but easy to implement).

## Generating the abundance of each group in each metagenome
A short script randomly generates the abundance of each group in a metagenome. The values are generated from a power law probability distribution (with a=0.2)
