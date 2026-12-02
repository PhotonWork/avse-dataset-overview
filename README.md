# Real2mix & VoxBlink2-AVSE

Dataset overview for audio-visual target speaker extraction.

Open [the dataset page](index.html) for an overview of recording protocols, corpus statistics, paired-target evaluation, training partitions, and file organization.

| Resource | Role | Scale |
| --- | --- | --- |
| Real2mix | Real-scene evaluation | 6,038 eligible mixtures; 12,076 target queries; 28 speakers |
| VoxBlink2-AVSE | Curated training and development | 250,828 audio–lip pairs; 28,421 identities; 766.17 hours |

This repository contains a static introduction and one listening-selected Real2mix demo, with the mixture, four B1/X1 model outputs, and two mouth-frame strips. It includes no model weights or complete dataset files. The demo is illustrative rather than an estimate of system success. Audio receives constant peak scaling and PCM16 encoding only; source hashes and gains are recorded in demos/manifest.json. Real2mix is publicly available on [Hugging Face](https://huggingface.co/datasets/phot0nqqq/Real2mix): 31 archive shards, 32.91 GB (30.65 GiB), plus metadata, checksums, and a loading helper. Real2mix is released under CC BY-NC 4.0. All recruited participants signed consent forms covering data collection and public release. VoxBlink2-AVSE file lists, split manifests, and curation instructions are released under CC BY-NC 4.0; upstream media are not redistributed or relicensed. Users obtain authorized VoxBlink2 access and extract the listed items themselves.

The site uses relative asset paths, local styles and scripts, and no external fonts, analytics, or API requests. All main content is readable without JavaScript; JavaScript adds language switching and a decorative schematic.

This public version links to a Hugging Face repository whose URL identifies the hosting account. It is not an anonymous resource page. An anonymous mirror of this version does not anonymize the linked repository; keep any review snapshot separate from this public release.
