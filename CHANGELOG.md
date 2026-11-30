# Changelog

All notable changes to the *cauris-resistance-catalogue* will be documented in this file.

The project uses semantic versioning for catalogue releases. Because the catalogue is a curated biological knowledge resource, a change in evidence classification, reference mapping, or interpretation may be release-significant even when the underlying variant identifier is unchanged.

## [0.1.0] - 2026-11-30

### Added

- Initial public release of the literature-curated *Candida auris* antifungal-resistance marker catalogue.
- Reference-aware B8441 gene map with paired V2 (`GCA_002759435.2`) and V3 (`GCA_002759435.3`) locus tags.
- Primary resistance-marker tables for:
  - azoles;
  - echinocandins;
  - amphotericin B / polyenes;
  - flucytosine.
- Evidence classifications distinguishing established, functionally validated, in-vivo-supported, experimental, and contextual markers.
- Curated ERG11 markers including Y132F, K143R, F126L, the V125A/F126L genotype, contextual V125A, and F444L.
- Curated FKS1 echinocandin markers including F635Y, F635L, F635 deletion, S639F, S639Y, D642Y, R1354S, R1354H, and R1354Y.
- TAC1b S611P and MRR1 N647T as literature-supported azole-resistance-associated markers.
- Separate experimental/research catalogue for variants identified through experimental evolution, including ERG11 E429*, ERG3 W182* and L207I, FKS1 M690I, CIS2 A27T, MEC3 A272V, FLO8 Q384*, and TAC1b F191del.
- Reference-specific mappings for ERG11, FKS1, TAC1b, MRR1, CDR1, FUR1, FCY2, ERG3, ERG6, FLO8, MEC3, PEA2, and CIS2.
- Reporting rules requiring reference-version consistency, exact variant identity, evidence-level reporting, and phenotype-aware interpretation.
- Literature reference list with DOI identifiers.
- Suggested repository layout for future machine-readable catalogue files.

### Corrected during curation

- Standardized the literature-supported FKS1 residue-635 marker as **F635Y**, rather than the previously transcribed F635M entry encountered during workflow validation.
- Separated ERG11 V125A from the V125A/F126L combined genotype and classified V125A alone as a contextual marker rather than a stand-alone resistance determinant.
- Removed unsupported historical mutation-to-gene assignments that could not be reconciled with published evidence and reference-specific locus annotations.

### Notes

- Version `0.1.0` is an initial curated release and should be treated as a research and genomic-surveillance knowledge resource, not a stand-alone clinical susceptibility interpretation system.
- Future releases should add machine-readable TSV catalogue files and automated validation of locus mappings and DOI metadata.
