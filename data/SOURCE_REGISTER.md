# Data and resource register

**S1:** UCI Room Occupancy Estimation dataset, ID 864

**Publisher landing page:** https://archive.ics.uci.edu/dataset/864/room+occupancy+estimation

**Verified resource locator / file instructions:** https://archive.ics.uci.edu/dataset/864/room+occupancy+estimation — UCI file download (CSV), CC BY 4.0. Use original timestamp-bearing file, not a transformation that removes time.

**Published rights/attribution:** CC BY 4.0: use UCI dataset citation/DOI from card, credit creators and state adaptations. No camera footage/personal identification.

**Required input / bounded scope:** UCI dataset 864, one room, integer occupancy classes actually observed, strictly chronological 60/20/20 split (adapt boundary to avoid same timestamp across sets), majority baseline + 1 classifier. No camera input.

Download Occupancy_Estimation.csv using dataset Files tab or `ucimlrepo.fetch_ucirepo(id=864)`. Preserve date and time columns from original CSV; inspect actual feature and target names. Use recorded occupancy count, not derived proxy. Keep chronological order.

## Acquisition control
Master documentation records publisher/resource information, not validation of local bytes. Participant must record resolved file URL or repository revision, actual file size, SHA-256 (archive and extracted member(s) where applicable), retrieval UTC date, encoding/schema, row count, dates, license notice, credit, source selection, and any conflicting terms in [source manifest](metadata/SOURCE_MANIFEST.md). Generated datasets require seed/version and generated file hashes. Use the actual verified upstream terms; do not redistribute if unclear. Third-party licence does not imply endorsement. Raw files should remain local or sourced directly; do not bundle without file-specific licence review.

## Change control
Unexpected source schema, changed bytes or licensing uncertainty: stop, document source/version change and affected outputs; use only stated fallback or obtain approval. No unsupported datasets. Test fixtures may be authored for logic checks and must be labelled; never represent them as observed source rows.

No paid data source is required. Internet may be needed for initial download. Exact source files, permissions and local execution are not yet certified by this register.