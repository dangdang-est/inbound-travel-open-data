# Suzhou OSM reference points v1

© OpenStreetMap contributors. This reference-point extract is provided under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See [OpenStreetMap copyright and attribution](https://www.openstreetmap.org/copyright).

[Download the complete machine-readable extract](suzhou-reference-points-v1.json). SHA-256: a671e7871c22032ee3a7ca3edbe3702b6b0202c7e02bd4b860356873da8675bb.

The extract contains 12 OSM-derived coordinates used by the Suzhou release candidate. The attribution and map-display projections duplicate those points. Source links, known object versions and extraction methods are recorded per point. The downloadable extract is the resulting dataset, including derived coordinates. A missing source revision indicates an older preserved reference with an unrecorded revision. Independent CC0 points and private trip data are outside this extract.

Release checklist: serve this README and the versioned JSON together at a stable HTTPS address, free of charge and without account or access restrictions. Link to the exact version from the app credit surface. Before deployment, compare the released app projections and OSM-derived fields delivered by Places/Trip with the download. If public delivery includes additional OSM-derived records or fields in the applicable dataset, include them in the matching release or supply the complete differences and reconstruction method. Retain earlier published versions.

Proposed destination: a separate public GitHub Pages repository, `dangdang-est/inbound-travel-open-data`, publishing only these two files to `suzhou/v1/`. The planned download is `https://dangdang-est.github.io/inbound-travel-open-data/suzhou/v1/suzhou-reference-points-v1.json`. After publication is authorized, verify anonymous HTTPS access and the downloaded SHA-256, then build the app with `EXPO_PUBLIC_SUZHOU_OSM_DOWNLOAD_ENABLED=true`. The official OSM copyright link remains available independently.

Backend scope: the Places and saved-Trip readers can return records across cities. The repository seeds include OSM-sourced records outside Suzhou. This download covers the Suzhou coordinate extract. Inventory any additional OSM-derived fields and records actually delivered by the release before claiming broader coverage. Do not include unrelated place fields, private trips, database backups, credentials, or the working repository in the publication.
