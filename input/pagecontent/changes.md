This page lists the changes in each version of the Molecular Definition Implementation Guide for Molecular Data Types, sorted by severity.

### Informative Ballot (version 1.0.0-ballot2)

This is the first publication of this implementation guide. Version 1.0.0-ballot1 was reserved for a September 2025 ballot that did not take place. The changes below are relative to the earlier development versions of this guide (CI builds). They were developed in Clinical Genomics work group sessions and have no Jira ticket.

#### Non-compatible Changes

* MolecularDefinition was part of FHIR R6 core up to 6.0.0-ballot3 and is now an additional resource of the [Clinical Genomics Incubator Implementation Guide](https://build.fhir.org/ig/HL7/cg-incubator/). The profiles are based on that resource, and all examples declare its `resourceDefinition` (applied [here](artifacts.html))
* Removed the CodeSystems and ValueSets of this guide. The profiles bind to the terminology of the Clinical Genomics Incubator Implementation Guide, which took over and extended these code systems; the encoding codes were mapped one to one (e.g. `nucleotide-dna-1letter-unambiguous` is now `nuc-dna-1-noamb`) (applied [here](terminology.html))

#### Non-substantive Changes

* Withdrew the two examples that used contained MolecularDefinition resources, `example-allelesliced-cyp2c19-1016-cont` and `example-sequence-fmr1-cgg-20x-edited-contained`, until the tooling supports contained additional resources. Their content is covered by `example-allelesliced-cyp2c19-1016g` and `example-sequence-fmr1-cgg-20x-edited-referenced` (applied [here](use-cases.html))
