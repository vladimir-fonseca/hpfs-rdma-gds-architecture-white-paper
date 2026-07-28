# High Performance Parallel File Systems

## RDMA and GPUDirect Storage

Independent technical architecture publication by Vladimir Fonseca.

Version: 1.0  
Status: Publication baseline  
Publication date: July 2026

## Publication

[Read the publication](paper/HPFS_RDMA_GDS_Architecture_White_Paper_v1.0.pdf)

This paper provides a vendor-neutral architecture and adoption framework for
using Remote Direct Memory Access (RDMA) and NVIDIA GPUDirect Storage (GDS)
with High Performance Parallel File Systems (HPFS) in AI and HPC
infrastructure.

The publication addresses:

- why TCP becomes a constraint at high throughput and high client concurrency;
- the distinct roles of RDMA and GDS in the storage-to-accelerator path;
- RoCEv2 fabric, congestion-control, topology, and security requirements;
- compatibility-mode and host-memory fallback behavior;
- operational risks and mitigations;
- staged qualification, activation, rollback, and production acceptance; and
- workload-oriented measurement and evidence requirements.

The paper does not prescribe a specific storage vendor, filesystem product, or
network implementation.

## Copyright and permitted use

Copyright © 2026 Vladimir Fonseca. All rights reserved.

This repository is publicly accessible, but the publication is not open source
and is not released under an open-content or Creative Commons license.

Permission is limited to accessing, downloading, and reading one authorized
copy for personal use or internal business evaluation; retaining that copy on
systems under the reader's or reader's organization's control; citing limited
portions with customary attribution; and sharing a hyperlink to the official
repository, release page, or PDF.

Republication, redistribution, mirroring, internal portal publication,
translation, adaptation, extraction of figures or substantial content,
derivative works, course use, commercial incorporation, shared-repository
publication, artificial-intelligence training, dataset use, embedding-corpus
use, and retrieval-augmented-generation corpus use require prior written
permission, except where independently permitted by applicable law.

See `LICENSE` for the complete permissions and restrictions.

## Third-party rights and independence

References to NVIDIA, CUDA, GPUDirect Storage, cuFile, RDMA, RoCEv2, Ethernet,
PCI Express, standards, products, protocols, interfaces, and other third-party
technologies are included solely for factual identification, technical
discussion, interoperability analysis, comparison, education, and commentary.

All third-party trademarks, service marks, trade names, product names,
standards, specifications, documentation, patents, and other intellectual
property remain the property of their respective owners. Nothing in this
repository grants any right or license under the intellectual property rights
of NVIDIA Corporation, the InfiniBand Trade Association, IEEE, PCI-SIG, any
storage or networking vendor, or any other third party.

This publication is independently authored. It is not sponsored, commissioned,
reviewed, approved, certified, or endorsed by NVIDIA Corporation, any storage
or networking vendor, any standards body, or any current or former employer of
the author.

No third-party logos, copied vendor diagrams, confidential material,
partner-only material, or non-public specifications are intentionally included.

See `NOTICE` for the complete third-party-rights and independence statement.

## Citation

Fonseca, Vladimir. *High Performance Parallel File Systems: RDMA and
GPUDirect Storage*. Version 1.0, July 2026.

Machine-readable citation metadata is provided in `CITATION.cff`.

## Repository contents

```text
.
├── .gitattributes
├── .gitignore
├── CHANGELOG.md
├── CITATION.cff
├── LICENSE
├── NOTICE
├── README.md
├── SHA256SUMS
└── paper/
    └── HPFS_RDMA_GDS_Architecture_White_Paper_v1.0.pdf
```
