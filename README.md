# Metust++ Permissive License (MPL)

**A permissive open-source license developed by Metust++.**

[![License](https://img.shields.io/badge/License-MPL%201.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0-informational.svg)](#versioning)
[![Type](https://img.shields.io/badge/License-Permissive-success.svg)](#license-overview)
[![Patent Grant](https://img.shields.io/badge/Patent-Explicit-blueviolet.svg)](#patent-grant)

The **Metust++ Permissive License (MPL)** is a permissive software license designed to provide developers, organizations, and companies with broad freedom to use, study, modify, distribute, and commercialize software.

MPL is inspired by the simplicity and permissive philosophy of the MIT License, while introducing more detailed explanations, an explicit patent grant, and additional provisions concerning redistribution, intellectual property, and liability.

Our objective is simple: **make software freedom understandable, accessible, and practical.**

---

## Table of Contents

- [Introduction](#introduction)
- [License Overview](#license-overview)
- [Philosophy](#philosophy)
- [Permissions](#permissions)
- [Requirements](#requirements)
- [Patent Grant](#patent-grant)
- [Commercial Use](#commercial-use)
- [Modification and Redistribution](#modification-and-redistribution)
- [Proprietary Software](#proprietary-software)
- [Third-Party Components](#third-party-components)
- [Warranty and Liability](#warranty-and-liability)
- [Using MPL](#using-mpl)
- [SPDX Identification](#spdx-identification)
- [Versioning](#versioning)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Contributing](#contributing)
- [Legal Information](#legal-information)

---

## Introduction

Software licensing determines how individuals and organizations can use, modify, and distribute software.

MPL was created to make these permissions explicit without introducing unnecessary restrictions on developers.

Unlike copyleft licenses, MPL does not require derivative works to adopt the same license or publish their source code.

Developers can use MPL-licensed software in personal projects, educational environments, commercial products, enterprise applications, and proprietary systems.

The original copyright and license notices must remain preserved when redistributing the covered software.

## License Overview

| Property | Description |
|---|---|
| Full name | Metust++ Permissive License |
| Abbreviation | MPL |
| Version | 1.0 |
| License type | Permissive |
| Copyright permission | Yes |
| Explicit patent grant | Yes |
| Patent retaliation | Yes |
| Personal use | Allowed |
| Educational use | Allowed |
| Commercial use | Allowed |
| Modification | Allowed |
| Redistribution | Allowed |
| Sublicensing | Allowed |
| Proprietary derivatives | Allowed |
| Source disclosure | Not required |
| Royalties | Not required |
| Mandatory contributions | No |

MPL is intended to be a straightforward permissive license with clearly documented permissions and conditions.

## Philosophy

MPL follows five fundamental principles.

### 1. Software Freedom

Developers should be able to use software without unnecessary restrictions.

### 2. Commercial Freedom

Open-source software should be usable in commercial products without mandatory royalty payments or revenue sharing.

### 3. Modification Freedom

Developers should be able to modify and improve software according to their requirements.

### 4. Redistribution Freedom

Software should be distributable through personal, educational, commercial, and organizational channels.

### 5. Intellectual Property Protection

Original copyright notices should remain preserved, and applicable patent permissions should be clearly established.

---

## Permissions

MPL grants the following permissions:

| Permission | Allowed |
|---|---|
| Use software | Yes |
| Copy software | Yes |
| Study source code | Yes |
| Modify source code | Yes |
| Create derivative works | Yes |
| Distribute source code | Yes |
| Distribute binaries | Yes |
| Sell copies | Yes |
| Use commercially | Yes |
| Integrate into proprietary applications | Yes |
| Sublicense | Yes |
| Publish modifications | Yes |
| Keep modifications private | Yes |

These permissions are granted worldwide, perpetually, non-exclusively, and royalty-free, subject to the license conditions and applicable law.

## Requirements

When redistributing MPL-licensed software or substantial portions of it, you must:

1. Preserve the original copyright notice.
2. Include the complete MPL license text.
3. Preserve applicable existing copyright, attribution, and permission notices.

You are not required to:

- Publish your modifications.
- Disclose proprietary source code.
- Contribute changes upstream.
- Advertise the original project.
- Provide technical support.
- Pay royalties.

These requirements are described in the canonical [LICENSE](LICENSE) file.

---

## Patent Grant

One important feature of MPL is its explicit patent grant.

Each Contributor grants recipients a worldwide, perpetual, non-exclusive, royalty-free patent license covering qualifying patent claims that the Contributor has the right to license.

This grant covers the making, having made, using, offering to sell, selling, importing, and otherwise transferring of the Software.

The grant applies to qualifying patent claims necessarily infringed by the Contributor's Contribution alone or by its combination with the Software to which it was submitted.

### Patent Retaliation

MPL includes a patent litigation termination provision.

If a Licensee initiates qualifying patent litigation alleging that the Software or a Contribution incorporated into it infringes a patent, the patent licenses granted to that Licensee under MPL terminate.

This provision does not automatically terminate the copyright permissions.

### Patent Ownership

MPL does not transfer patent ownership.

It grants only the specific patent permissions described in the license.

---

## Commercial Use

Commercial use is explicitly permitted.

MPL-licensed software can be incorporated into:

- Commercial desktop applications.
- Mobile applications.
- Web applications.
- Enterprise software.
- Subscription-based services.
- Commercial libraries.
- Cloud services.
- Proprietary products.
- Paid development tools.
- Software development frameworks.

There is no obligation to share revenue or pay royalties to the original Copyright Holder.

## Modification and Redistribution

MPL allows developers to modify and redistribute software.

You can:

- Add new functionality.
- Improve performance.
- Fix bugs.
- Change internal architecture.
- Rewrite components.
- Integrate additional dependencies.
- Create derivative products.
- Distribute modified versions.

Modifications do not transfer ownership of the original software.

Your independently created contributions remain subject to their applicable copyright and licensing terms.

## Proprietary Software

MPL does not impose a requirement that proprietary applications become open-source.

You may incorporate MPL-licensed components into closed-source products.

For example:

```text
MyApplication/
├── LICENSE
├── README.md
├── src/
│   ├── main.rs
│   └── application.rs
└── dependencies/
    └── mpl_component/
```

Your application may remain proprietary while the incorporated MPL-covered component remains subject to its original license requirements.

You must preserve the required notices and license text when redistributing the covered component.

---

## Third-Party Components

MPL only applies to software explicitly distributed under the Metust++ Permissive License.

Third-party dependencies may have independent licensing requirements.

For example:

```toml
[dependencies]
some_library = "1.0"
another_library = "2.0"
```

The licensing conditions of these dependencies must be evaluated independently.

MPL does not override third-party licenses.

---

## Warranty and Liability

MPL software is provided "AS IS", without warranties of any kind, express or implied, to the maximum extent permitted by applicable law.

The Authors and Copyright Holders do not guarantee:

- Error-free operation.
- Compatibility with every environment.
- Continuous availability.
- Security or absence of vulnerabilities.
- Fitness for a particular purpose.
- Continued maintenance or support.

To the maximum extent permitted by applicable law, the Authors and Copyright Holders disclaim liability for damages arising from the use or distribution of the Software, as described in the LICENSE file.

---

## Using MPL

To apply MPL to a software project, include the complete license text in a file named `LICENSE` in the project's root directory.

Recommended structure:

```text
my-project/
├── LICENSE
├── README.md
├── Cargo.toml
├── NOTICE
└── src/
    ├── main.rs
    └── lib.rs
```

### Rust Projects

For Rust packages, Cargo supports license metadata in `Cargo.toml`.

Until MPL receives an official SPDX License List identifier, a custom identifier can be used:

```toml
[package]
name = "my-project"
version = "0.1.0"
edition = "2024"
license = "LicenseRef-MetustPlusPlus-Permissive-1.0"
```

### Source Code Headers

A source file can identify its applicable license using an SPDX-compatible custom reference:

```rust
// SPDX-License-Identifier: LicenseRef-MetustPlusPlus-Permissive-1.0
// Copyright (c) 2026 Metust++
```

For other programming languages, use their corresponding comment syntax.

### Binary Distributions

When distributing compiled binaries, include the complete MPL license text and applicable copyright notices in an appropriate location, such as a `licenses/` directory or accompanying documentation.

---

## SPDX Identification

MPL is intended to be identifiable through the Software Package Data Exchange (SPDX) ecosystem.

### Proposed Identity

| Field | Value |
|---|---|
| License name | Metust++ Permissive License |
| Abbreviation | MPL |
| Version | 1.0 |
| Desired SPDX identifier | `MPL` |
| Current custom reference | `LicenseRef-MetustPlusPlus-Permissive-1.0` |
| SPDX registration | Not yet approved |

The custom `LicenseRef-` identifier is used because MPL is not currently included in the official SPDX License List.

### Official SPDX Resources

- [SPDX License List](https://spdx.org/licenses/)
- [SPDX GitHub Repository](https://github.com/spdx/license-list-XML)
- [SPDX License Submission Instructions](https://github.com/spdx/license-list-XML/blob/main/DOCS/request-new-license.md)
- [SPDX Online License Submission](https://tools.spdx.org/app/submit_new_license/)

The intended short identifier is `MPL`, subject to SPDX review and approval.

MPL must not be represented as an officially registered SPDX identifier before acceptance.

---

## Versioning

MPL uses a versioned licensing system.

| Version | Status | Description |
|---|---|---|
| 1.0 | Current | Initial release with explicit patent provisions |

### Version 1.0

Version 1.0 establishes:

- Permissive copyright permissions.
- Explicit patent licensing.
- Patent litigation termination.
- Commercial use permissions.
- Modification and redistribution rights.
- Warranty disclaimers.
- Liability limitations.
- Third-party component provisions.

The version number identifies the actual legal text and must not be changed merely because of an SPDX registration.

Future versions, if any, will be separately documented.

---

## Frequently Asked Questions

### Is MPL an open-source license?

MPL is designed as a permissive open-source license. However, it has not received OSI approval.

### Can I use MPL software commercially?

Yes. Commercial use is explicitly permitted.

### Can I use MPL software in closed-source applications?

Yes. You do not have to publish your application's source code.

### Do I need to pay royalties?

No. MPL does not require royalty payments for exercising its permissions.

### Do I need to contribute modifications?

No. Contributions to the original project are voluntary.

### Can I modify the original software?

Yes. You can modify, adapt, extend, and improve it.

### Can I redistribute modified software?

Yes. You must preserve the applicable original copyright and license notices.

### Does MPL include a patent grant?

Yes. Section 4 establishes an explicit patent grant for qualifying patent claims.

### Does MPL transfer patent ownership?

No. It grants limited patent permissions without transferring ownership.

### Is MPL officially registered with SPDX?

Not yet. Its intended identifier is `MPL`, but it must first be reviewed and accepted by the SPDX Legal Team.

### Is MPL the same as the Mozilla Public License?

No. MPL stands for Metust++ Permissive License in this project. It is a separate custom license and is not the Mozilla Public License.

### Can I use MPL for projects outside Metust++?

Yes. The license is not restricted to projects developed by Metust++.

### Can companies adopt MPL?

Yes. Individuals, organizations, educational institutions, and companies can use MPL.

---

## Contributing

Contributions to the MPL documentation and supporting materials are welcome.

Possible contributions include:

- Documentation improvements.
- Typographical corrections.
- Clarifications.
- Examples.
- Translations.
- Compatibility research.
- SPDX submission preparation.

Contributions must not silently alter the legal meaning of the canonical license text.

Proposed changes to the license itself must be reviewed separately from documentation changes.

---

## Legal Information

The Metust++ Permissive License is an independently drafted license.

It is inspired by permissive licensing principles, including those found in the MIT License, and includes additional patent provisions.

MPL is not affiliated with, endorsed by, or equivalent to the MIT License, Apache License, Mozilla Public License, or any other existing license.

The license text is provided as a legal licensing document and has not been professionally reviewed. Its enforceability and interpretation may vary by jurisdiction.

For authoritative licensing terms, always consult the complete [LICENSE](LICENSE) file rather than relying solely on this README.

---

## About Metust++

**Metust++** is the organization behind the development and publication of the Metust++ Permissive License.

MPL is intended to provide a reusable licensing option for software projects across different programming languages, platforms, and development environments.

---

<p align="center">
  <strong>Metust++ Permissive License</strong>
  <br/>
  Version 1.0
  <br/><br/>
  Developed by Metust++
  <br/>
  Software freedom through clear permissions.
</p>
