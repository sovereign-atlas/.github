# Sovereign ATLAS — Organization Profile Repository (`.github`)

> [!ABSTRACT]
> This repository (`sovereign-atlas/.github`) serves as the administrative and identity root for the **Sovereign ATLAS** organization on GitHub ([github.com/sovereign-atlas](https://github.com/sovereign-atlas)).

In accordance with GitHub's organization profile convention, this repository separates two distinct surfaces:

- **`profile/README.md`**: The public organization profile rendered on the homepage of [github.com/sovereign-atlas](https://github.com/sovereign-atlas).
- **`README.md`** *(this file)*: The technical repository documentation for engineers, auditors, and autonomous agents inspecting the `.github` infrastructure.

---

## 01. Repository Topology

```text
sovereign-atlas/.github (local: atlas-github-profile/)
├── profile/
│   └── README.md             # Public organization profile rendered on GitHub
├── .fcg/                     # Fractal Cognitive Governance (ZTAA topology)
│   ├── routing.json          # Domain routing and parent constraints (atlas)
│   └── contracts/            # Signed agent contracts
├── CHANGELOG.md              # Release and structural change history
├── README.md                 # Technical repository overview (this file)
└── .gitignore
```

## 02. Identity & Design Standards

- **Clinical Sobriety:** Public surfaces follow the *Engineering Longevity* standard—clean, structured Markdown without badge clutter or transient marketing copy.
- **Native Dark/Light Compatibility:** Content is authored in plain Markdown first (and vector-first SVGs when visual assets are introduced) so it renders cleanly across all GitHub themes.
- **Local-First Authority:** The local workspace remains the canonical source of truth; public surfaces are updated deliberately as specifications and primitives mature.

## 03. Governance (FCG / ZTAA)

This repository includes an `.fcg/` matrix conforming to **Fractal Cognitive Governance (FCG v1.0)**:

- **Logical Identity:** `domain_id: "atlas-github-profile"`, `domain_type: "project"`, with `requires_parent: "atlas"` defined in [`.fcg/routing.json`](./.fcg/routing.json).
- **Zero-Trust Agentic Architecture (ZTAA):** Structural mutations and compliance checks are mediated by scoped subordinate contracts (`fcg_topologist_01` and `fcg_compliance_auditor_01`).

---

*Engineered under **Sovereign ATLAS** — Engineering Longevity.*
