# molecular-definition-data-types
FHIR Implementation guide that defines shared data types for molecular definitions

Build Implementation Guide: https://build.fhir.org/ig/HL7/molecular-definition-data-types/

## Building locally
Build scripts are not kept in this repository: the IG Publisher reports scripts committed to an IG's repository as an error. Get `_build.sh` / `_build.bat` from https://github.com/HL7/ig-publisher-scripts (they are git-ignored here), or run the IG Publisher directly:

```
java -jar publisher.jar -ig .
```

## Writing Prompt
The following can be used an AI prompt to review the documentation (make suggestions to improve the prompt):

> I am writing guidance for an HL7 FHIR data exchange standard for genomics. We have pages in markdown that provides guidance for the standard. Check for basic grammar rules. Make sure text is written in clear language for both technical and clinical audiences. Keep the guidance consise without losing meaning. Identify any redundent or conflicting statements. If there is a concept that is unclear, don't guess before making recommendations - ask me first for clarity.
