# Decision records

Why the platform is shaped the way it is — the decisions that would cost the
most to rediscover. Several are recorded retrospectively from earlier internal
records; the dates in each Status line are the decision dates, not the
publication dates.

The format is deliberately small: Context (the forces), Decision (what and
why), Consequences (what got better, what it costs, and **what it rules out**
— the section that saves the next person from re-proposing a rejected path).

| ADR | Decision |
|---|---|
| [0001](adr-0001-neutral-core-and-addon-seams) | The core stays content-neutral; capability beyond it plugs into seams as out-of-tree addons — UI slots and ingest, and since 2026-10 notices |
| [0002](adr-0002-prepackaged-playback) | Transcode once at ingest; serve pre-packaged HLS/CMAF — no per-session runtime transcoding |
| [0003](adr-0003-catalog-cqrs-sole-writer) | One catalog writer (katalog-manager); scalable read side (katalog-api); nobody else touches the DB |
| [0004](adr-0004-per-product-streaming-origins) | Streaming origins are per-product, not one shared streamer |
| [0005](adr-0005-kafka-event-bus-and-schema-contracts) | Stage handoffs are Kafka events under a tenant prefix; schemas are published contracts |
| [0006](adr-0006-operator-owned-runtime) | Polyrepo + a front-door repo that pins releases + an operator that owns the runtime |
| [0007](adr-0007-identity-modes) | Three identity modes on one CR field: bundled, broker, external — `broker` is not built yet |
| [0008](adr-0008-single-origin-deployment-profiles) | Deployment profiles set routing and the OIDC issuer together; single-origin path routing is the LAN default — not built, and its plain-http profiles cannot sign in |
| [0009](adr-0009-pull-based-addon-installation) | Addons are installed by pulling their manifest; the platform creates their UI, owned by key — no addon identity needed to appear |
| [0010](adr-0010-addon-component-groups-and-setup) | An addon is a group of components with one primary; it owns its configuration, the platform shows component and setup state and links to where it is edited |
| [0011](adr-0011-addon-charts-installed-by-the-operator) | Addons are standard Helm charts the operator installs from one `ZaentrumAddon` per addon, planned and checked against guardrails before anything applies — no package format of our own, no GitOps controller required |
| [0012](adr-0012-catalog-identity-for-addons) | Addons hand over and look up by identity: ingest takes a series' or movie's identity, the read side answers what the library holds by identity, and an addon's topics come from its manifest — proposed, not built |
| [0013](adr-0013-live-rungs-safety-net) | Live rungs beside the package: lower SDR renditions made segment by segment by a supervised pool of warm GPU workers, offered in the same master playlist so the player switches without a reload — the encoder leaves the stream origin; accepted after a spike (the warm worker 2–4× faster than a command per segment for HDR, every crash recovered within one segment) |
| [0014](adr-0014-subtitles-in-every-language) | Subtitles in the instance's languages for every title: where the source brings none in a language, the platform converts the script, translates the best subtitle the title has, or transcribes the audio first — marked as made, never replacing the source's own; proposed, measured by a spike first |
| [0015](adr-0015-the-package-is-the-master) | The package is the master for every title, made to the pipeline's rules (HEVC within a cap, bit depth and HDR10 kept, AAC stereo, every subtitle as it is); an original is deleted once its package lacks nothing but what the spec drops (surround, lossless audio, Dolby Vision kept as HDR10, 3D) — the players draw every subtitle format, ASS and VobSub everywhere and PGS on iOS and Cast still ahead of the code |

## Adding one

New ADRs take the next number and the same skeleton. Two rules carried over
from hard experience: state only what is *shipped* as fact — design that is
ahead of the code is marked as such, because docs that describe an unshipped
platform cost more than no docs; and never name internal infrastructure or
acquisition tooling (CI enforces this).
