<!-- [KK] README standard: public developer SDK -->
<!-- Ocean Sunset — Coastal Edition: theme-aware slogan and organization-credit assets. -->
<!-- Add the approved brand banner above the title when available. -->

<h1 align="center">Workshop [KK]</h1>

<p align="center"><strong>Create something. Make it yours.</strong></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/slogan-dark.svg">
    <img src="assets/branding/slogan-light.svg" alt="everything&#x27;s okay 🌴">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/kokonutkrew"><img src="https://img.shields.io/badge/KK-Kokonut%20Krew-805B08?labelColor=805A36" alt="KK: Kokonut Krew"></a>
  <img src="https://img.shields.io/badge/status-in%20development-orange" alt="Status: In development">
  <img src="https://img.shields.io/badge/Lua-modules-000080" alt="Lua: Modules">
  <img src="https://img.shields.io/badge/Python-tooling-3776AB" alt="Python: Tooling">
  <img src="https://img.shields.io/badge/architecture-extensible-0969B3" alt="Architecture: Extensible">
</p>

<!-- Enable the license and CI badges after verifying the repository license and workflow.
<p align="center">
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License: MIT">
  </a>
  <a href="https://github.com/kokonutkrew/kk-warcraft-sdk/actions/workflows/test.yml">
    <img src="https://github.com/kokonutkrew/kk-warcraft-sdk/actions/workflows/test.yml/badge.svg" alt="CI">
  </a>
</p>
-->

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#sdk-components">SDK</a> ·
  <a href="#getting-started">Get Started</a> ·
  <a href="#module-development">Modules</a> ·
  <a href="#public-api">API</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#contributing">Contribute</a> ·
  <a href="#financial-contributors">Support</a>
</p>

---

## Overview

Workshop [KK] is the public developer toolkit and SDK for the [KK] World of Warcraft ecosystem. Its purpose is to help independent developers and community members create lightweight, modular addons that integrate with Kokonut Core [KK] across supported game clients.

Workshop will provide documented public APIs, client compatibility interfaces, reusable templates, examples, testing utilities, and tools for building and distributing modules. Developers should be able to work independently without access to the private [KK] development monorepo or relying on proprietary development tools.

Ordinary players will not need to install Workshop. Kokonut Core [KK] will provide the in-game runtime, while Companion [KK] will provide optional desktop installation and update functionality.

> **Project status:** Foundation phase. The SDK repository has been established, but the APIs, tools, commands, and workflows described below are planned unless explicitly identified in a published release. This README does not establish the availability of a working SDK or a stable public API.

<!-- DEMONSTRATION: Add a verified module creation or SDK workflow GIF when available.
<p align="center">
  <img src="docs/assets/demonstrations/overview.gif" alt="Workshop [KK] demonstration" width="800">
</p>
-->

---

## SDK Components

| Component | Planned responsibility |
| --- | --- |
| **Public API definitions** | Versioned Lua interfaces, annotations, and IDE autocomplete |
| **Module templates** | Standard addon structure, lifecycle hooks, TOC files, and metadata |
| **Module generator** | Create a new module with minimal boilerplate |
| **Compatibility interfaces** | Document shared Kokonut Core adapters and client capabilities |
| **Example modules** | Demonstrate registration, events, settings, UI, and localization |
| **Package builder** | Produce distributable archives and release metadata |
| **Manifest validator** | Validate package identity, dependencies, and supported clients |
| **Testing utilities** | Lua API mocks, automated checks, and local testing guidance |
| **Developer documentation** | API reference, integration guides, and migration notes |
| **CI templates** | Optional workflows for validating and packaging independent modules |

### Architecture

```mermaid
flowchart TD
    S["Workshop [KK]: definitions, tools and examples"] --> D[Independent module developer]
    D --> M[Community addon module]
    O[Official addon modules] --> A[Versioned public module API]
    M --> A
    A --> C["Kokonut Core [KK]: runtime"]
    C --> F[Forever]
    C --> R[Retail]
    C --> X[Other supported clients]
    M -. optional approved catalog listing .-> P["Companion [KK]"]
```

The SDK is a development-time resource. Modules use the public runtime API supplied by a compatible version of Kokonut Core [KK]; they do not need to bundle the Python tooling, SDK examples, or test utilities.

---

## Design Principles

- **Modularity:** Allow developers to create focused, independently installable addons.
- **Performance:** Favor event-driven processing, bounded caches, and minimal idle resource use.
- **Portability:** Use shared compatibility interfaces and capability detection where practical.
- **Stability:** Version public contracts and document breaking changes and migrations.
- **Independence:** Do not require access to private repositories to develop or distribute modules.
- **Accessibility:** Keep addon functionality freely available and encourage accessible interfaces and localization.
- **Security and privacy:** Respect protected game APIs, avoid unnecessary data collection, and validate release artifacts.
- **Community:** Welcome code, documentation, translations, testing, ideas, and independent extensions.

---

## Client Compatibility

| Client | SDK development target |
| --- | --- |
| Forever | Initial development and testing target |
| Retail (Mainline) | Planned compatibility target |
| Classic Era and other Classic variants | Future evaluation |

Client support will be declared per module and release. API presence alone does not guarantee a feature is available or permitted in all contexts. Developers must respect client-specific restrictions, including protected operations and combat restrictions, and test features on every client they claim to support.

---

## Getting Started

The first SDK release will include installation instructions, pinned tooling requirements, and a minimal working example. Until then, developers can clone the repository to follow its development:

```bash
git clone https://github.com/kokonutkrew/kk-warcraft-sdk.git
cd kk-warcraft-sdk
```

The intended development environment includes Git, a Lua-capable editor (such as VS Code with Lua Language Server), Python for SDK tooling, a supported World of Warcraft client, and a compatible release of Kokonut Core [KK] when available. Exact prerequisites will be documented with the initial SDK release.

No private repository access, paid membership, or desktop companion will be required to develop an ordinary compatible Lua module using the public SDK.

### Proposed Developer Workflow

1. Create a module using the SDK template or generator.
2. Declare a unique module ID, required Kokonut Core API version, dependencies, and supported clients.
3. Implement functionality against documented public interfaces.
4. Run validation and automated tests, then test inside each target game client.
5. Build and inspect the distributable addon archive.
6. Publish through your own repository or distribution channel. Optionally submit for inclusion in the future [KK] community catalog.

The SDK command-line interface and exact packaging conventions are not yet finalized.

---

## Module Development

### Proposed Module Structure

```text
exampleauthor_examplemodule/
├── exampleauthor_examplemodule.toc
├── init.lua
├── defaults.lua
├── features/
├── ui/
├── locales/
├── tests/
├── module.json
├── README.md
└── LICENSE
```

The final template will distinguish files required at runtime from developer-only files. Tests, documentation media, and development tooling should not be unnecessarily included in addon packages.

### Module Identity and Branding

| Item | Proposed convention |
| --- | --- |
| Official product name | `Guildmate [KK]` |
| Official addon folder | `Guildmate [KK]` |
| Official base TOC | `Guildmate [KK].toc` |
| Official catalog ID | `kk.guildmate` |
| Shared runtime dependency ID | `kk.kokonut-core` |
| Public Lua namespace | `kk` |
| Independent product name | `Example Module` |
| Independent addon folder | `exampleauthor_examplemodule` |
| Independent module ID | `exampleauthor.examplemodule` |
| Compatibility designation | Compatible with [KK] |

Official branded folder names and matching TOCs require client-specific validation before release; tooling must preserve spaces and brackets literally. The `[KK]` product suffix is reserved for official products unless explicitly authorized. Independent developers retain their own project identity and may accurately describe compatibility without implying endorsement or affiliation. Use unique addon folder names, global identifiers where necessary, SavedVariables names, and module IDs to avoid collisions.

### Distribution Standards

Modules intended for the future community catalog will be expected to provide readable source, explicit licensing, accurate compatibility and dependency declarations, valid package metadata, and a documented release location. Packages should not contain executables or unrelated files. Catalog submission and review rules will be published before submissions open.

Modules run within the shared WoW addon environment; Kokonut Core [KK] is not a security sandbox. Developers and users should understand the trust involved in installing third-party code.

---

## Public API

The public API will be versioned independently of Kokonut Core [KK] releases. The initial design will focus on interfaces proven useful by official modules before declaring them stable.

| API area | Intended responsibility |
| --- | --- |
| Module lifecycle | Registration, initialization, enablement, and cleanup |
| Events | Event subscription, dispatch, and unregistration |
| Compatibility | Client detection, capabilities, and normalized game APIs |
| Settings and profiles | Defaults, persistent configuration, and migrations |
| UI | Shared controls, dialogs, and presentation conventions |
| Logging and diagnostics | Module-scoped messages and troubleshooting |
| Localization | Translation registration and string lookup |

These are proposed API areas, not implemented functions or guaranteed namespaces. Released API definitions will specify signatures, behavior, supported contexts, and minimum versions. Internal implementation details should not be used as extension contracts.

Backward compatibility, deprecation notices, and migration guidance will be priorities once the public API reaches a stable release. Experimental interfaces may change during preview development.

---

## Directory Structure

Proposed public repository layout:

```text
kk-warcraft-sdk/
├── .github/
│   └── workflows/          # Public validation and packaging workflows
├── api/                    # Public Lua API definitions and annotations
├── templates/              # Module and project scaffolding templates
├── examples/               # Reference addon modules
├── tools/                  # Public Python tooling
├── schemas/                # Versioned package metadata schemas
├── tests/                  # SDK tests and WoW API mocks
├── docs/
│   └── assets/             # Documentation and demonstration media
├── pyproject.toml          # Python tooling configuration (planned)
├── LICENSE                 # Intended MIT license for SDK-owned components
└── README.md
```

Folders and files will be introduced as implementation progresses. Detailed directory documentation will be maintained separately when the structure stabilizes.

---

## Documentation

| Resource | Location |
| --- | --- |
| SDK downloads and release notes | [GitHub Releases](https://github.com/kokonutkrew/kk-warcraft-sdk/releases) |
| SDK bugs and feature requests | [GitHub Issues](https://github.com/kokonutkrew/kk-warcraft-sdk/issues) (when enabled) |
| Developer discussions | [GitHub Discussions](https://github.com/kokonutkrew/kk-warcraft-sdk/discussions) (when enabled) |
| Official addons and runtime releases | [kk-warcraft](https://github.com/kokonutkrew/kk-warcraft) |
| API reference, tutorials, compatibility matrix | To be published with SDK releases |

---

## Roadmap

- [ ] Define the initial module and package metadata contracts.
- [ ] Establish Kokonut Core [KK] and exercise the shared interfaces in official modules.
- [ ] Publish public Lua API annotations and module templates.
- [ ] Implement Python scaffolding, validation, and packaging tools.
- [ ] Add example modules, API mocks, and automated tests.
- [ ] Publish an SDK preview with developer setup and compatibility guidance.
- [ ] Validate the SDK through independent module development.
- [ ] Stabilize the initial public API and document migration policies.
- [ ] Establish community submission, review, and catalog integration.

The roadmap represents planned work rather than guaranteed release dates.

<!-- Add a link to the verified GitHub Project board once configured. -->

---

## Related Projects

| Repository | Responsibility |
| --- | --- |
| [kk-warcraft](https://github.com/kokonutkrew/kk-warcraft) | Public ecosystem hub, official releases, and user resources |
| [kk-warcraft-dev](https://github.com/kokonutkrew/kk-warcraft-dev) | Private development monorepo and release infrastructure |
| [kk-warcraft-sdk](https://github.com/kokonutkrew/kk-warcraft-sdk) | Public developer SDK and contribution hub |
| [kk](https://github.com/kokonutkrew/kk) | General-purpose development toolkit; access subject to repository visibility |

Designated SDK components will be developed and tested alongside Kokonut Core [KK] in the private monorepo, then published here through a controlled release process. Accepted public SDK contributions will be integrated upstream before subsequent publishing to avoid overwriting community work. The public SDK must remain independently usable.

---

## Contributing

We welcome developers, testers, translators, documentation writers, designers, and other community members.

For SDK improvements, open an issue or submit a focused pull request when those workflows are available. Include the SDK version, target game client and build, relevant Kokonut Core version, reproduction steps, and test results where applicable. Remove personal or account information from logs.

Independent modules may be maintained in the author's own repository under a license of their choice, subject to applicable policies and any catalog requirements. Contributions to official [KK] products will follow a separate review and licensing process.

Formal contribution guidelines, review requirements, and the public-to-private synchronization workflow will be documented as the project matures. All contributions must respect applicable Blizzard policies and third-party licensing obligations.

### Security

Please do not post exploitable vulnerabilities, credentials, or sensitive information in public issues. A private vulnerability reporting channel will be documented before public software distribution begins.

---

## About [KK]

[KK] stands for Kokonut Krew and also reflects `kk`, the familiar online shorthand for okay. We build approachable, reliable software with a community-minded outlook and a subtle island influence. The goal is to make the experience a little easier for players and developers alike.

---

## Contributors

Thank you to everyone who helps improve the SDK, including those contributing code, testing across clients, writing documentation, translating interfaces, and sharing ideas.

<!-- Add the repository-specific contributor gallery and contributors.md link once populated.
<a href="https://github.com/kokonutkrew/kk-warcraft-sdk/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=kokonutkrew/kk-warcraft-sdk" alt="Workshop [KK] repository contributors">
</a>
-->

---

## Financial Contributors

Voluntary financial support helps sustain [KK] development, compatibility testing, documentation, infrastructure, and community resources. Official addon functionality and updates will not require financial contributions. Supporters do not receive exclusive addon features in exchange for funding.

Funding links and supporter recognition will be added when official funding channels are established. Contributions are entirely optional.

<!-- Add verified funding links and .github/FUNDING.yml when configured. Keep solicitation outside the game. -->

---

## License and Acknowledgments

The intended license for original public SDK components, including API definitions, templates, examples, and tooling, is the MIT License. See the repository's `LICENSE` file once confirmed and any component-specific third-party notices for the applicable terms. This README does not itself grant a software license.

SDK licensing does not automatically extend to Kokonut Core [KK], official addons, Companion [KK], private development infrastructure, third-party dependencies, or [KK] branding. Each component is governed by its accompanying license and applicable rights.

Workshop [KK] is an independent project and is not affiliated with, endorsed by, or sponsored by Blizzard Entertainment. World of Warcraft and Warcraft are trademarks or registered trademarks of Blizzard Entertainment, Inc., in the United States and/or other countries.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/signature-dark.svg">
    <img src="assets/branding/signature-light.svg" alt="everything&#x27;s kk 🌴 · Built by Kokonut Krew · [KK]">
  </picture>
</p>
