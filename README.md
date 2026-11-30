# Literature-curated *Candida auris* antifungal-resistance marker catalogue

**Catalogue scope:** B8441 reference-aware resistance markers for genomic surveillance and FungiPhyloGen downstream reporting.  
**Reference assemblies:** B8441 V2 (`GCA_002759435.2`) and B8441 V3 (`GCA_002759435.3`).  
**Catalogue date:** 30 November 2026.

> [!IMPORTANT]
> This catalogue contains published *Candida auris* variants with clinical, functional, in-vivo, recurrent-hotspot, or experimental evidence relevant to antifungal resistance.
>
> Detection of a listed genotype does **not** replace antifungal susceptibility testing. Interpret variants together with MIC results, clade, reference version, allele depth, coverage, genotype quality, and the full resistance genotype.
>
> B8441 V2 and V3 locus tags are **not interchangeable**. Report each result with the reference version, locus tag, genomic position, REF/ALT, HGVS.c, and HGVS.p whenever available.

## Evidence classification

| Evidence level | Meaning |
|---|---|
| **Established** | Recurrent clinical association with functional, in-vivo, or strong hotspot support |
| **Functionally validated** | Variant or mechanism was introduced, reverted, deleted, or otherwise genetically tested |
| **In-vivo supported** | Resistance phenotype demonstrated in an animal model |
| **Experimental candidate** | Identified during experimental evolution but not yet a routine clinical resistance predictor |
| **Contextual marker** | Useful for clade/genotype interpretation but insufficient alone to call resistance |

## B8441 V2/V3 resistance-gene map

The locus relationships below were checked against the B8441 V2 and V3 GenBank annotations. Where both annotations encode the same protein sequence, exact protein-sequence identity was used to confirm the V2-to-V3 relationship.

| Gene | Function | B8441 V2 locus | B8441 V3 locus |
|---|---|---|---|
| **ERG11** | Lanosterol 14-alpha-demethylase; azole target | `B9J08_001448` | `B9J08_03698` |
| **FKS1** | 1,3-beta-glucan synthase; echinocandin target | `B9J08_000964` | `B9J08_02922` |
| **TAC1b** | Transcriptional regulator of azole-efflux pathways | `B9J08_004820` | `B9J08_04780` |
| **MRR1** | Regulator of the Mrr1/Mdr1 azole-resistance pathway | `B9J08_004061` | `B9J08_01918` |
| **CDR1** | ABC transporter; azole efflux pump | `B9J08_000164` | `B9J08_02123` |
| **FUR1** | Uracil phosphoribosyltransferase; flucytosine pathway | `B9J08_004076` | `B9J08_01933` |
| **FCY2** | Cytosine permease; flucytosine uptake | `B9J08_002435` | `B9J08_05445` |
| **ERG3** | Sterol C-5 desaturase | `B9J08_003737` | `B9J08_01595` |
| **ERG6** | Sterol 24-C-methyltransferase | `B9J08_005340` | `B9J08_04223` |
| **FLO8** | Transcription factor; experimental multidrug-resistance candidate | `B9J08_000401` | `B9J08_02359` |
| **MEC3** | DNA-damage checkpoint protein | `B9J08_003102` | `B9J08_00960` |
| **PEA2** | Polarisome/cell-polarisation component | `B9J08_001356` | `B9J08_03606` |
| **CIS2** | Gamma-glutamyltransferase; experimental echinocandin-resistance candidate | `B9J08_003232` | `B9J08_01093` |

## Primary resistance-associated variants

### Azoles

| Gene | Variant | V2 locus | V3 locus | Evidence | Interpretation | Literature |
|---|---|---|---|---|---|---|
| **ERG11** | `Y132F` | `B9J08_001448` | `B9J08_03698` | Established / functional | Recurrent azole-resistance determinant | Healey et al. 2018; DOI `10.1128/AAC.01427-18` |
| **ERG11** | `K143R` | `B9J08_001448` | `B9J08_03698` | Established / functional | Recurrent azole-resistance determinant | Healey et al. 2018; DOI `10.1128/AAC.01427-18` |
| **ERG11** | `F126L` | `B9J08_001448` | `B9J08_03698` | Established / functional | Major resistance-associated component of the Clade III V125A/F126L genotype | Williamson et al. 2022; DOI `10.1128/AAC.01624-21` |
| **ERG11** | `V125A/F126L` | `B9J08_001448` | `B9J08_03698` | Functionally supported combined genotype | Clade III-associated genotype with reduced triazole susceptibility | Williamson et al. 2022; DOI `10.1128/AAC.01624-21` |
| **ERG11** | `V125A` alone | `B9J08_001448` | `B9J08_03698` | Contextual marker | Report as Clade III-associated/contextual; do not use alone as a resistance call | Williamson et al. 2022; DOI `10.1128/AAC.01624-21` |
| **ERG11** | `F444L` | `B9J08_001448` | `B9J08_03698` | Functionally validated | Increased azole resistance, especially with TAC1b S611P | Li et al. 2021; DOI `10.1128/AAC.02663-20` |
| **TAC1b** | `S611P` | `B9J08_004820` | `B9J08_04780` | Functionally validated | Contributes to azole resistance with ERG11 F444L | Li et al. 2021; DOI `10.1128/AAC.02663-20` |
| **MRR1** | `N647T` | `B9J08_004061` | `B9J08_01918` | Functionally validated | Reduces azole susceptibility through MDR1 upregulation | Li et al. 2022; DOI `10.1128/AAC.00067-22` |

### Echinocandins

| Gene | Variant | V2 locus | V3 locus | Evidence | Interpretation | Literature |
|---|---|---|---|---|---|---|
| **FKS1** | `F635Y` | `B9J08_000964` | `B9J08_02922` | Established / in-vivo supported | Strong echinocandin-resistance marker | Sharma et al. 2022; DOI `10.1128/AAC.01652-21` |
| **FKS1** | `F635L` | `B9J08_000964` | `B9J08_02922` | Established / in-vivo supported | Echinocandin-resistance marker | Sharma et al. 2022; DOI `10.1128/AAC.01652-21` |
| **FKS1** | `F635del` | `B9J08_000964` | `B9J08_02922` | Experimental / hotspot evidence | F635 codon deletion associated with marked caspofungin MIC increase | Carolus et al. 2021; DOI `10.1128/mBio.03333-20` |
| **FKS1** | `S639F` | `B9J08_000964` | `B9J08_02922` | Established / in-vivo supported | Recurrent FKS1 resistance-hotspot mutation | Sharma et al. 2022; DOI `10.1128/AAC.01652-21` |
| **FKS1** | `S639Y` | `B9J08_000964` | `B9J08_02922` | In-vivo supported | Echinocandin-resistance-associated hotspot mutation | Hirayama et al. 2023; DOI `10.1128/AAC.01243-22` |
| **FKS1** | `D642Y` | `B9J08_000964` | `B9J08_02922` | In-vivo supported | Echinocandin-resistance-associated hotspot mutation | Hirayama et al. 2023; DOI `10.1128/AAC.01243-22` |
| **FKS1** | `R1354S` | `B9J08_000964` | `B9J08_02922` | Established / in-vivo supported | Strong resistance phenotype | Sharma et al. 2022; DOI `10.1128/AAC.01652-21` |
| **FKS1** | `R1354H` | `B9J08_000964` | `B9J08_02922` | In-vivo supported | Resistance may occur despite borderline in-vitro MIC | Hirayama et al. 2023; DOI `10.1128/AAC.01243-22` |
| **FKS1** | `R1354Y` | `B9J08_000964` | `B9J08_02922` | In-vivo supported | Resistance may occur despite borderline in-vitro MIC | Hirayama et al. 2023; DOI `10.1128/AAC.01243-22` |

### Amphotericin B / polyenes

| Gene | Variant type | V2 locus | V3 locus | Evidence | Interpretation | Literature |
|---|---|---|---|---|---|---|
| **ERG6** | Resistance-associated mutation / loss of normal Erg6 function | `B9J08_005340` | `B9J08_04223` | Functionally validated clinical mechanism | Disrupts ergosterol biosynthesis and can cause high-level amphotericin-B resistance | Rybak et al. 2022; DOI `10.1016/j.cmi.2021.11.024` |

> Do not classify every ERG6 missense substitution as amphotericin-B resistance-associated. Prioritise published variants and predicted loss-of-function changes for expert review.

### Flucytosine

| Gene | Variant type | V2 locus | V3 locus | Evidence | Interpretation |
|---|---|---|---|---|---|
| **FUR1** | High-impact / loss-of-function variants | `B9J08_004076` | `B9J08_01933` | Resistance-mechanism gene | Flag nonsense, frameshift, start-loss and other validated high-impact variants |
| **FCY2** | High-impact / loss-of-function variants | `B9J08_002435` | `B9J08_05445` | Resistance-mechanism gene | Loss of cytosine-permease function can impair flucytosine uptake |

## Experimental-evolution / research markers

> [!NOTE]
> These variants are valuable for research reporting and hypothesis generation, but should not automatically be interpreted as established clinical resistance determinants.

| Drug class | Gene | Variant | V2 locus | V3 locus | Evidence | Literature |
|---|---|---|---|---|---|---|
| Azoles / polyenes | **ERG11** | `E429*` | `B9J08_001448` | `B9J08_03698` | Experimental evolution | Carolus et al. 2021; DOI `10.1128/mBio.03333-20` |
| Amphotericin B / azoles | **ERG3** | `W182*` | `B9J08_003737` | `B9J08_01595` | Experimental evolution | Carolus et al. 2021; DOI `10.1128/mBio.03333-20` |
| Echinocandins | **FKS1** | `M690I` | `B9J08_000964` | `B9J08_02922` | Experimental evolution | Carolus et al. 2021; DOI `10.1128/mBio.03333-20` |
| Echinocandins | **ERG3** | `L207I` | `B9J08_003737` | `B9J08_01595` | Experimental evolution | Carolus et al. 2021; DOI `10.1128/mBio.03333-20` |
| Echinocandins | **CIS2** | `A27T` | `B9J08_003232` | `B9J08_01093` | Experimental evolution | Carolus et al. 2021; DOI `10.1128/mBio.03333-20` |
| Amphotericin B | **MEC3** | `A272V` | `B9J08_003102` | `B9J08_00960` | Experimental evolution | Carolus et al. 2021; DOI `10.1128/mBio.03333-20` |
| Amphotericin B | **FLO8** | `Q384*` | `B9J08_000401` | `B9J08_02359` | Experimental evolution | Carolus et al. 2021; DOI `10.1128/mBio.03333-20` |
| Azoles | **TAC1b** | `F191del` | `B9J08_004820` | `B9J08_04780` | Experimental evolution; associated with increased CDR1 expression | Carolus et al. 2021; DOI `10.1128/mBio.03333-20` |

## Additional resistance-mechanism genes

These genes are biologically relevant but should not be treated as simple SNP lookup targets unless a specific variant has supporting evidence.

| Gene / pathway | V2 / V3 locus | Relevance | Reporting recommendation |
|---|---|---|---|
| **CDR1** | `B9J08_000164` / `B9J08_02123` | Major ABC azole-efflux transporter | Report validated variants, copy-number gains or expression evidence; do not classify arbitrary missense SNPs as resistance markers |
| **MRR1** | `B9J08_004061` / `B9J08_01918` | Regulates MDR1 | `N647T` is a supported resistance-associated allele |
| **UPC2** | Reference-specific locus should be resolved before automated SNP reporting | Regulates ERG11 and the Mrr1/Mdr1 pathway | Treat primarily as a resistance-mechanism gene unless the exact variant has direct evidence |
| **MDR1** | Reference-specific locus should be resolved before automated SNP reporting | Major facilitator transporter | Prefer expression or validated regulatory evidence |

## Reporting rules

1. **Do not identify resistance from gene name alone.**  
   A nonsynonymous variant in a resistance-related gene is not automatically a resistance mutation.

2. **Require a version-matched locus.**  
   B8441 V2 and V3 locus tags must never be mixed.

3. **Report exact variant identity.**  
   Retain genomic position, REF/ALT, locus tag, HGVS.c and HGVS.p.

4. **Report evidence level.**  
   Separate established, functionally validated, in-vivo-supported, experimental and contextual variants.

5. **Retain uncatalogued variation.**  
   Novel missense substitutions should be reported as observed variants without automatically assigning a resistance phenotype.

6. **Flag high-impact variants for review.**  
   Stop-gained, frameshift, start-loss, splice-disrupting and large-deletion variants in genes such as `FUR1`, `FCY2`, `ERG3`, `ERG6` and `FKS1` require expert review even where the exact change is not yet catalogued.

7. **Genotype does not replace phenotype.**  
   Resistance calls should be interpreted together with antifungal susceptibility testing whenever MIC data are available.

## References

1. **Carolus H, Pierson S, Muñoz JF, et al.** Genome-wide analysis of experimentally evolved *Candida auris* reveals multiple novel mechanisms of multidrug resistance. *mBio*. 2021;12:e03333-20. DOI: `10.1128/mBio.03333-20`.

2. **Li J, Coste AT, Liechti M, Bachmann D, Sanglard D, Lamoth F.** Novel ERG11 and TAC1b mutations associated with azole resistance in *Candida auris*. *Antimicrobial Agents and Chemotherapy*. 2021;65:e02663-20. DOI: `10.1128/AAC.02663-20`.

3. **Li J, Coste AT, Bachmann D, Sanglard D, Lamoth F.** Deciphering the Mrr1/Mdr1 pathway in azole resistance of *Candida auris*. *Antimicrobial Agents and Chemotherapy*. 2022;66:e00067-22. DOI: `10.1128/AAC.00067-22`.

4. **Sharma D, Paul RA, Rudramurthy SM, et al.** Impact of FKS1 genotype on echinocandin in-vitro susceptibility in *Candida auris* and in-vivo response in a murine model of infection. *Antimicrobial Agents and Chemotherapy*. 2022;66:e01652-21. DOI: `10.1128/AAC.01652-21`.

5. **Rybak JM, Barker KS, Muñoz JF, et al.** In-vivo emergence of high-level resistance during treatment reveals the first identified mechanism of amphotericin-B resistance in *Candida auris*. *Clinical Microbiology and Infection*. 2022;28:838-843. DOI: `10.1016/j.cmi.2021.11.024`.

6. **Li J, Aubry L, Brandalise D, Coste AT, Sanglard D, Lamoth F.** Upc2-mediated mechanisms of azole resistance in *Candida auris*. *Microbiology Spectrum*. 2024;12:e03526-23. DOI: `10.1128/spectrum.03526-23`.

7. **Cauldron NC, Shea T, Cuomo CA.** Improved genome assembly of *Candida auris* strain B8441 and annotation of B11205. *Microbiology Resource Announcements*. 2024;13. DOI: `10.1128/mra.00512-24`.

## Catalogue maintenance


## License

The *cauris-resistance-catalogue* is licensed under the
Creative Commons Attribution 4.0 International License (CC BY 4.0).

You may share and adapt the catalogue for any purpose, provided appropriate
credit is given and changes are indicated.

Software utilities added to this repository may be distributed under a
separate software license where indicated.
