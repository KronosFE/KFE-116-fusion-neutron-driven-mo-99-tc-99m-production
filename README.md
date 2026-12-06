# KFE-116: A Fusion-Neutron-Driven Mo-99 / Tc-99m Production Route from the Hyperion Breeder

- **Paper:** [10.5281/zenodo.24613586](https://doi.org/10.5281/zenodo.24613586)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> Technetium-99m is the workhorse of diagnostic nuclear medicine, and almost all of it reaches the clinic through generators loaded with its parent molybdenum-99, produced by uranium fission in a small and ageing set of research reactors whose outages have repeatedly strained the supply. This original record sets out a fission-free alternative grounded entirely in established public nuclear data. The Hyperion breeder is a compact spherical tokamak whose mission is tritium breeding, which is to say it is first a bright 14.1 MeV neutron source: at the public canon design point it runs a fusion power of 85.04 MW at a gain of 3.076, and about 0.800 of that power (67.79 MW) leaves as DT neutrons, an order of 3e19 neutrons per second that follows directly from the public fusion power. The fast reaction 100Mo(n,2n)99Mo has a threshold near 9 MeV and a broad cross-section peak of about 1.5 b at 14 to 15 MeV, so the DT neutron at 14.1 MeV sits on the peak, a region thermal and epithermal reactors cannot reach. Molybdenum-99, half-life 65.94 h, then feeds the ordinary technetium generator: about 87.5 percent of its decays populate technetium-99m, half-life 6.01 h, whose 140.5 keV gamma is the near-ideal imaging line. A conceptual order-of-magnitude saturation activity from A = N sigma phi is of order 1e3 Ci per 100 g of enriched 100Mo at a fast flux of order 1e14, clearly labelled as an estimate and not a measured yield or plant capacity. The honest limit is stated plainly: the fast route makes carrier-added molybdenum-99, of lower specific activity than no-carrier-added fission product, so it needs gel-type or concentration generators rather than the classic alumina column. All nuclear data are cited to ENDF/B-VIII.0, the IRDFF-II dosimetry library, the IAEA evaluations, and the NNDC and DDEP decay data. The breeder (Hyperion) has a fuel mission and makes no net-electricity claim; medical-isotope production is a co-product of its neutron economy. Public baseline only: no financial, supply-chain, or intellectual-property content.

## What is in this repository

| Path | Contents |
|---|---|
| [`a-fusion-neutron-driven-mo-99-tc-99m-production-route-from-the.pdf`](a-fusion-neutron-driven-mo-99-tc-99m-production-route-from-the.pdf) | The paper, print-clean PDF |
| [`a-fusion-neutron-driven-mo-99-tc-99m-production-route-from-the.html`](a-fusion-neutron-driven-mo-99-tc-99m-production-route-from-the.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-116%20%E2%80%94%20a-fusion-neutron-driven-mo-99-tc-99m-production-route/a-fusion-neutron-driven-mo-99-tc-99m-production-route-from-the.html)) |
| [`KFE-116_package/`](KFE-116_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-116_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-116_LICENSE-DATA`](KFE-116_package/KFE-116_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-116_package
sh KFE-116_verify.sh       # check every file against its SHA-256 checksum
sh KFE-116_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-116_REPRODUCE.md`](KFE-116_package/KFE-116_REPRODUCE.md).
Provenance and validation: [`KFE-116_PROVENANCE.md`](KFE-116_package/KFE-116_PROVENANCE.md).
Field definitions: [`KFE-116_DATA_DICTIONARY.md`](KFE-116_package/KFE-116_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *A Fusion-Neutron-Driven Mo-99 / Tc-99m Production Route from the Hyperion Breeder*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24613586

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
