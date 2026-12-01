# Archived examples

## FSH sources (`examples/`)

These files are the original FSH sources of the MolecularDefinition examples
(Allele, Genotype, Haplotype, Sequence, Variation). They are **not part of the
build**: SUSHI only reads `input/fsh`, so nothing in this folder is compiled.

MolecularDefinition is an additional resource from `hl7.fhir.uv.cg-incubator`.
Every instance, contained ones included, must declare `resourceDefinition`, and
SUSHI cannot set that element. The examples are therefore maintained as JSON in
`input/examples`. Those JSON files are the source of truth; changes made here
have no effect on the IG.

The files are kept for reference (comments, commented-out rules) and in case
SUSHI gains support for `resourceDefinition` later.

## Contained examples (`contained-examples/`)

These JSON examples used contained MolecularDefinition resources:

- `MolecularDefinition-example-allelesliced-cyp2c19-1016-cont.json`, counterpart of `example-allelesliced-cyp2c19-1016g`
- `MolecularDefinition-example-sequence-fmr1-cgg-20x-edited-contained.json`, counterpart of `example-sequence-fmr1-cgg-20x-edited-referenced`

The IG Publisher currently drops `resourceDefinition` on contained additional resources, so these examples always fail validation (see https://chat.fhir.org/#narrow/channel/179165-committers/topic/Additional.20Resources.20examples.20issue). Their content is covered by the referenced counterparts, so they were removed from the IG for the January 2027 ballot.

**Restore them once the tooling supports contained additional resources:** move the files back to `input/examples`, re-enable their `resources:` entries in `sushi-config.yaml`, restore the links in `input/pagecontent/use-cases.md`, and remove `deprecated="true"` from their artifacts in `FHIR-molecular-definition-data-types.xml` (and in HL7/JIRA-Spec-Artifacts).
