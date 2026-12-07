# THUCrack50k Dataset Tables

Dataset composition tables accompanying the study of geometry-controlled crack synthesis using a three-stage decoupled generation strategy.

THUCrack50k contains 57,321 image–mask pairs in the reported benchmark: 42,714 training, 6,005 validation, and 8,602 test pairs. The dataset construction combines source tracing, dataset classification, perceptual-hash duplicate screening, and unified partitioning. The associated generation strategy separates background restoration, crack-mask generation, and crack-texture synthesis, allowing background semantics, crack geometry and topology, and visual texture to be modeled and controlled through distinct conditions.

## Files

- [Dataset source categories](dataset_source_categories.csv) — source classification and reported unit counts.
- [THUCrack50k dataset partitions](THUCrack50k_dataset_partitions.csv) — dataset-level training, validation, test, and total counts for 49 named entries.

This release contains statistical tables and their descriptions. It does not distribute image or mask files, image-level split manifests, model implementations, or trained weights. The counts describe the benchmark reported in the study; they are not the original download sizes of the contributing datasets. Source images remain subject to their respective original terms.

## Dataset source categories

| Category | Definition | Units |
|---|---|---|
| Independent | Separately acquired and annotated | 48 |
| Covered | Entirely contained in another release | 6 |
| Overlapping | Partly shared across related releases | 5 |
| Incremental | Supplement to a composite release | 5 |
| Composite | Combination of existing datasets | 8 |

The category counts refer to 72 source units traced from 55 public releases, rather than the number of rows in the partition inventory below.

## Dataset partitions

| Dataset | Training | Validation | Test | Total |
|---|---|---|---|---|
| Asphalt3k | 1407 | 234 | 667 | 2308 |
| AsphaltCrack300 | 624 | 78 | 79 | 781 |
| BCL11k | 8901 | 990 | 1099 | 10990 |
| BeijingHighway465 | 372 | 46 | 47 | 465 |
| BuildCrack358 | 285 | 36 | 36 | 357 |
| CCSS670 | 535 | 67 | 67 | 669 |
| CDLN1k | 707 | 79 | 250 | 1036 |
| Ceramic100 | 70 | 15 | 15 | 100 |
| CFD118 | 61 | 10 | 47 | 118 |
| CRACK500 | 250 | 48 | 200 | 498 |
| CrackMap120 | 96 | 12 | 12 | 120 |
| CrackSC197 | 152 | 19 | 20 | 191 |
| CrackSeg3k | 2205 | 247 | 349 | 2801 |
| CrackTAV484 | 349 | 39 | 96 | 484 |
| CrackTree260 | 234 | 26 | 0 | 260 |
| DeepCrack537 | 263 | 30 | 236 | 529 |
| DIC530 | 301 | 129 | 100 | 530 |
| EdmCrack600 | 480 | 60 | 60 | 600 |
| FCNCrack776 | 620 | 78 | 78 | 776 |
| GAPS384 | 353 | 4 | 27 | 384 |
| Kaggle800 | 640 | 80 | 80 | 800 |
| KaggleConcrete458 | 228 | 28 | 29 | 285 |
| KICT200 | 42 | 5 | 6 | 53 |
| LCW4k | 3043 | 340 | 376 | 3759 |
| LSCD143 | 91 | 11 | 41 | 143 |
| Masonry240 | 130 | 14 | 96 | 240 |
| MCS246 | 196 | 25 | 25 | 246 |
| NCCD5k | 4310 | 539 | 539 | 5388 |
| NHA12D80 | 60 | 7 | 8 | 75 |
| S2DS743 | 558 | 87 | 93 | 738 |
| ShadowCrack210 | 113 | 13 | 84 | 210 |
| SUT130 | 104 | 13 | 13 | 130 |
| TopoDS7k | 5356 | 1285 | 533 | 7174 |
| TunnelCrack919 | 661 | 74 | 184 | 919 |
| TUT1k | 978 | 139 | 281 | 1398 |
| UAV102 | 81 | 10 | 11 | 102 |
| UAV315 | 252 | 31 | 32 | 315 |
| UAV5k | 4194 | 524 | 525 | 5243 |
| UAV75 | 50 | 10 | 15 | 75 |
| CrackNJ156 | 124 | 16 | 16 | 156 |
| CSB1k | 854 | 95 | 106 | 1055 |
| DSI2k | 960 | 244 | 192 | 1396 |
| CrSpEE2k | 1424 | 168 | 218 | 1810 |
| AEL58 | 0 | 0 | 58 | 58 |
| CrackLS315 | 0 | 0 | 315 | 315 |
| CRKWH100 | 0 | 0 | 100 | 100 |
| Stone331 | 0 | 0 | 331 | 331 |
| Facade390 | 0 | 0 | 390 | 390 |
| Road420 | 0 | 0 | 420 | 420 |
| Total | 42714 | 6005 | 8602 | 57321 |

All samples from AEL58, CrackLS315, CRKWH100, Stone331, Facade390, and Road420 are allocated to the test partition to evaluate transfer to unseen source distributions.
