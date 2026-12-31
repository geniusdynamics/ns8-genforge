# GenForge modules index for NS8

This is the official GenForge NS8 index of modules built for Nethserver 8.
Wit All the cool Modules We have curated for you

### Table of Contents

<!-- TOC -->

- [GenForge modules index for NS8](#genforge-modules-index-for-ns8)
  - [Table of Contents](#table-of-contents)
  - [Application List](#application-list)
  - [Website and publishing](#website-and-publishing)
  - [Pinning image tags (pins.yml)](#pinning-image-tags-pinsyml)
  - [Quality score](#quality-score)
- [Categories](#categories)
  - [1) Auth & SSO](#1-auth--sso)
  - [2) Backend as a Service](#2-backend-as-a-service)
  - [3) Design](#3-design)
  - [4) Digital Signature](#4-digital-signature)
  - [5) ERP & CRM](#5-erp--crm)
  - [6) Marketing](#6-marketing)
  - [7) File Hosting](#7-file-hosting)
  - [8) Form Building](#8-form-building)
  - [9) Market SAAS](#9-market-saas-)
  - [10) Messaging](#10-messaging-)
  - [11) No Code Database](#11-no-code-database)
  - [12) Note Taking](#12-note-taking)
  - [13) Passwords](#13-passwords)
  - [14) Project Management](#14-project-management)
  - [15) PAAS(Platform As A Service)](#15-paasplatform-as-a-service)
  - [16) Scheduling](#16-scheduling)
  - [17) Video Conferencing](#17-video-conferencing)
  - [18) Web Analytics](#18-web-analytics-)
  - [19) Workflow Automation](#19-workflow-automation)
  - [20) Database](#20-database)
  - [21) Documents And Files](#21-documents-and-files-)
  - [22) List manager](#22-list-manager-)
  - [23) Finance](#23-finance)
  - [24) HR](#24-hr)
  - [25) Documentation & Wiki](#25-documentation--wiki)
  - [26) Tools](#26-tools)
  <!-- TOC -->

Metadata are built every 6 hours at 00:25, 06:25, 12:25, 18:25 UTC and on each commit to the `main` branch.

If you want to add a module to this repository, just follow the
[instructions](https://nethserver.github.io/ns8-core/modules/new_module/#step-5-publish-to-ns8-software-repository)
for `ns8-repomd`, finally open the pull request here!

To use the modules listed here as NS8 repository, see the [manual
page](https://docs.nethserver.org/projects/ns8/en/latest/modules.html#software-repositories)
and set the following URL:

```shell
https://forge.genius.ke/ns8/updates/
```

Alternative URL:

```shell
https://raw.githubusercontent.com/geniusdynamics/ns8-genforge/repomd/ns8/updates/

```
## Website and publishing

The `repomd` workflow builds everything and publishes one tree:

| Path | Content |
| --- | --- |
| `/index.html`, `/favicon.svg` | The website, copied from `.site/`. |
| `/catalog.json` | Extra data for the website, built by `buildsite.py`. |
| `/pipeline.json` | CI state of each module for the Pipeline dialog, built by `buildpipeline.py` (gh-pages only). |
| `/ns8/updates/repodata.json` | The repository metadata NethServer reads, built by `createrepo.py`. |
| `/ns8/updates/<module>/` | Logo and screenshots of each module. |
| `/CNAME`, `/.nojekyll` | Custom domain and plain file serving for GitHub Pages. |

The same commit is pushed to two branches:

- `repomd`, read through `raw.githubusercontent.com` by NethServer and by the [NS8 App Index](https://github.com/NethServer/ns8-apps).
- `gh-pages`, served by GitHub Pages on `https://forge.genius.ke/`.

So both repository URLs always serve the same files. In the repository settings, GitHub Pages must use **Deploy from a branch**, branch `gh-pages`, folder `/ (root)`, with `forge.genius.ke` as custom domain.

What each file does:

- `createrepo.py` only writes `repodata.json`. It is kept close to the NethForge original.
- `buildsite.py` writes `catalog.json`: stars, release dates and the [quality score](#quality-score) of each published module, plus the `ns8-*` repositories of the organization that are not published yet. The website lists those under "In development". The "Alternative to" and upstream links come from the tables of this README.
- `site.json` holds the settings: organization, custom domain, `tools` (`ns8-*` repositories that are not modules) and `exclude` (repositories to hide).
- `.site/index.html` is the website. It loads `repodata.json` and `catalog.json` in the browser, and still works when `catalog.json` is missing.

### Pipeline dashboard

The **Pipeline** button in the website header opens a dialog with the CI state of every module:
the release group (from the GitHub releases), the "Publish images" run of the current `dev` commit,
the "Test dev on QEMU" run that followed it, the latest "Test main on QEMU" run, the open pull
requests to `dev` and from `dev` to `main`, how far `dev` is ahead of `main`, and the next step.
Modules created without a `dev` branch are read on `main`: their row follows the `main` commit and
its "Test main on QEMU" run, and the next step says the module works on `main` alone.
It can be filtered by group, by status and by name. The dialog loads `pipeline.json` only when it
opens; when the file is missing or more than three hours old, it says so.

- `buildpipeline.py` writes `pipeline.json` from the GitHub REST API, with `GITHUB_TOKEN`. It covers
  every `ns8-*` repository of the organization with a "Test module on QEMU" workflow, whether the file
  is `test-module.yml` (older modules) or `test-module-qemu.yml` (modules from the current kickstart),
  except the `tools` and `exclude` lists of `site.json`. It makes about five calls per module and stops
  before the rate limit runs out; a repository that fails is reported on its row and does not stop the run.
- The `pipeline` workflow runs it every hour and right after `repomd`, and commits only `pipeline.json`
  on top of the current `gh-pages` tree. `repomd` copies the existing `pipeline.json` when it rebuilds
  `gh-pages`, and the two workflows share one concurrency group so they never push at the same time.

```bash
GITHUB_TOKEN=$(gh auth token) python3 buildpipeline.py --output /tmp/forge/pipeline.json
```

To preview the website locally, build a copy of the published tree and serve it:

```bash
mkdir -p /tmp/forge/ns8/updates && cp -a .site/. /tmp/forge/ && cp -a */ /tmp/forge/ns8/updates/
```

```bash
curl -sSo /tmp/forge/ns8/updates/repodata.json https://raw.githubusercontent.com/geniusdynamics/ns8-genforge/repomd/ns8/updates/repodata.json
```

```bash
python3 buildsite.py --repodata /tmp/forge/ns8/updates/repodata.json --output /tmp/forge/catalog.json
```

```bash
python3 -m http.server -d /tmp/forge 8000
```

## Pinning image tags (pins.yml)

`pins.yml` lets you control image visibility and ordering for modules to support staged upgrades and hide broken tags. Each module key contains a list of pin rules:

- `tag: <semver>`, `prepend: <True|False>` — ensure a specific tag is listed; prepend True puts it at the top, False appends it.
- `match: "<Python semver match string>"`, `remove: True` — hide matching tags from clients. E.g. `<2.0.0`.
- `match: "<Python semver match string>"` (or an exact `tag`), `min_from: <semver>` — require an installed module version before offering that target as an upgrade. The strictest matching floor wins; stricter image labels are preserved.
- `required: True` on a pinned `tag` — fail generation if the checkpoint image cannot be inspected. Missing or malformed pin configuration also stops publication, preserving the previous published repository.

Use cases:

- Maintain upgrade path across breaking releases (e.g., Nextcloud NC27→NC28):

  ```yml
  nextcloud:
    - { tag: 1.2.1, prepend: False }
  ```

- Keep a known-good baseline visible for older cores:

  ```yml
  core:
    - { tag: 2.9.6, prepend: True }
  ```

- Hide buggy module versions:

  ```yml
  mail:
    - { match: "1.7.0", remove: True }
    - { match: "1.7.1", remove: True }
  ```

Editing workflow:

- Edit `pins.yml` and commit to `main` branch; metadata will rebuild automatically on schedule and on push.
- Prefer `prepend: True` only for critical baseline tags; otherwise use `prepend: False` to keep natural ordering.
- Use `remove: True` for temporary blacklisting; add comments with issue references for traceability.

### ERPNext upgrade path

GenForge keeps **4.2.0** and **5.0.0** available as mandatory migration checkpoints.
NS8 Software Center and automatic updates use the generated
`org.nethserver.min-from` labels to select the next eligible version:

| Installed ERPNext module | Next upgrade offered |
| --- | --- |
| Below `4.2.0` | `4.2.0` |
| `4.2.0` through versions below `5.0.0` | `5.0.0` |
| `5.0.0` or newer | The newest eligible release newer than the installed version |

These are NS8 **module** versions, not ERPNext application versions. New installs
can still use the latest release. Pins retain both checkpoints even as later
releases are published. Targets above `4.2.0` require at least `4.2.0`; targets
above `5.0.0` require at least `5.0.0`. Pin order alone does not enforce this path:
NS8 sorts versions before applying the minimum-version labels (core 2.10+).

NS8 caches repository metadata for up to an hour. Refresh it before upgrading.
An administrator can clear the configured repository's cache and then reopen
Software Center (replace `REPOSITORY_NAME` with the configured repository name):

```bash
redis-cli DEL cluster/repository_cache/REPOSITORY_NAME
```

Direct `update-module` / `api-cli` commands bypass repository upgrade selection.
Run only checkpoints newer than the installed version and wait for each upgrade
to complete successfully. Replace `erpnext1` with the installed instance ID:

```bash
# Only when the installed module is below 4.2.0:
update-module ghcr.io/geniusdynamics/erpnext:4.2.0 erpnext1

# After reaching 4.2.0, and only while below 5.0.0:
update-module ghcr.io/geniusdynamics/erpnext:5.0.0 erpnext1
```

Only after reaching `5.0.0` should a later published tag be selected for a manual
CLI update. Do not use a latest-version CLI command to skip the checkpoints.

## Quality score

The [NS8 apps catalog](https://github.com/NethServer/ns8-apps) shows each app with a quality score out of 9. The score does not judge the software; it measures how complete the listing is, so administrators can choose with confidence. The crawler computes every check from public data and the new score appears after the next crawl.

| Check | Passes when | How to fix it |
| --- | --- | --- |
| GitHub topic `ns8` | The code repository has the `ns8` topic. | GitHub: gear icon next to "About", then Topics. |
| Standard categories | `categories` is not empty and every entry is a Software Center category: `collaboration`, `communication`, `core`, `database`, `development`, `documentation`, `monitoring`, `multimedia`, `office`, `security`, `storage`, `system_administration`, `web`. | Replace custom names in `metadata.json`. |
| Logo | The app has a logo in `repodata.json`. | Put a `logo.png` next to `metadata.json`. |
| Screenshots | The app has at least one screenshot in `repodata.json`. | Put PNG files in a `screenshots/` folder next to `metadata.json`. |
| Description of 60+ characters | `description.en` is at least 60 characters long. | Write one or two sentences about what the software does for the user. |
| Translated description | `description` has a language besides `en`. | Add `fr`, `it`, `de`, `es`, `pt`, `pt_BR`, `eu` or any other. |
| Documentation and bug links | `docs.documentation_url` and `docs.bug_url` are both set. | Fill both in `metadata.json`. |
| Minimum core label | The image of the version shown has the `org.nethserver.min-core` label. | Add `--label="org.nethserver.min-core=3.x.y"` in `build-images.sh` and publish a release. |
| License file | GitHub detects a license in the code repository. | Add a `LICENSE` file with a standard license at the repository root. |

When `docs.code_url` is missing or points to a repository the crawler cannot read, the topic and license checks fail, and stars and dates stay empty.

### Example of a complete `metadata.json`

```json
{
  "name": "dnshelper",
  "description": {
    "en": "Manage DNS records through DNS provider APIs, for other modules",
    "de": "Verwaltet DNS-Einträge über die APIs von DNS-Anbietern, für andere Module",
    "es": "Gestiona registros DNS a través de las API de los proveedores DNS, para otros módulos",
    "eu": "DNS erregistroak kudeatzen ditu DNS hornitzaileen APIen bidez, beste moduluentzat",
    "fr": "Gère les enregistrements DNS via les API des hébergeurs DNS, pour les autres modules",
    "it": "Gestisce i record DNS tramite le API dei provider DNS, per altri moduli",
    "pt": "Gere registos DNS através das APIs dos fornecedores de DNS, para outros módulos",
    "pt_BR": "Gerencia registros DNS por meio das APIs dos provedores de DNS, para outros módulos"
  },
  "categories": [
    "system_administration",
    "security"
  ],
  "authors": [
    {
      "name": "Dan Brown",
      "email": "dan@familybrown.org"
    }
  ],
  "docs": {
    "terms_url": "https://github.com/danb35/ns8-dnshelper/blob/master/TERMS.md",
    "documentation_url": "https://github.com/danb35/ns8-dnshelper/blob/master/docs/USER-GUIDE.md",
    "bug_url": "https://github.com/danb35/ns8-dnshelper/issues",
    "code_url": "https://github.com/danb35/ns8-dnshelper",
    "relnotes_url": "https://github.com/danb35/ns8-dnshelper/releases"
  },
  "source": "ghcr.io/danb35/dnshelper"
}
```

Each module directory also needs a `logo.png` and a `screenshots/` folder, next to its `metadata.json`.

Under settings, Chose Software Repository

![image](https://github.com/geniusdynamics/ns8-genforge/assets/16150798/512b9de4-cb81-44ab-9565-ce4f22e7c692)

Click on Add Repository
![image](https://github.com/geniusdynamics/ns8-genforge/assets/16150798/b8ca4b2d-7125-46fb-89fd-ad4d92fadb19)

Define the Repo URL as shown below with the Define URL
![image](https://github.com/geniusdynamics/ns8-genforge/assets/16150798/b05787f2-4184-4d0d-a805-7a159a1e8859)
Then CLick Add

**Enabling Testing Repo**

For testing Purposes, you may enable the testing Toggle.

Note that Apps installed with Testing Toggle enable may not be suitable for production

## Application List

All apps are sorted by categories and listed alphabetically. Click on the stars badge to visit the product's GitHub repository. Apps not yet listed but available in the Software Center can be added upon request. **Happy searching!**

<!-- BEGIN STARTUP LIST FOR APPS -->

# Categories

## 1) Auth & SSO

| Category       | Company                              | Description                                                             |                                                            GitHub Stars                                                             |                                                                            Alternative to                                                                            |                            NS8link                            |
| :------------- | :----------------------------------- | :---------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------: |
| **Auth & SSO** | [Zitadel](https://zitadel.com/)      | User authentication and session management framework                    |       [![GitHub Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social)](https://github.com/zitadel/zitadel)       |                                                        [Okta](https://okta.com/), [Auth0](https://auth0.com/)                                                        |   [NS8link](https://github.com/geniusdynamics/ns8-zitadel/)   |
| **Auth & SSO** | [Authentik](https://goauthentik.io/) | User authentication and session management framework                    | [![GitHub Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social)](https://github.com/goauthentik/authentik) |                                                        [Okta](https://okta.com/), [Auth0](https://auth0.com/)                                                        | [NS8link](https://github.com/geniusdynamics/ns8-goauthentik/) |
| **Auth & SSO** | [2FAuth](https://docs.2fauth.app/)   | web based self-hosted alternative to One Time Passcode (OTP) generators |          [![GitHub Stars](https://img.shields.io/github/stars/Bubka/2FAuth?style=social)](https://github.com/Bubka/2FAuth)          | [Google Authenticator](https://github.com/google/google-authenticator), [Microsoft authenticator](https://www.microsoft.com/en-us/security/mobile-authenticator-app) |   [NS8link](https://github.com/geniusdynamics/ns8-2fauth/)    |
| **Auth & SSO** | [Keycloak](https://www.keycloak.org/) | Identity and access management with single sign-on, OpenID Connect and SAML | [![GitHub Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social)](https://github.com/keycloak/keycloak) | [Okta](https://okta.com/), [Auth0](https://auth0.com/) | [NS8link](https://github.com/geniusdynamics/ns8-keycloak/) |

## 2) Backend as a Service

| Category                 | Company                              | Description                                                |                                                            GitHub Stars                                                             |              Alternative to              |                           NS8link                            |
| :----------------------- | :----------------------------------- | :--------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------: | :----------------------------------------------------------: |
| **Backend as a Service** | [PocketBase](https://pocketbase.io/) | Backend server with REST APIs to manage core backend needs | [![GitHub Stars](https://img.shields.io/github/stars/pocketbase/pocketbase?style=social)](https://github.com/pocketbase/pocketbase) | [Firebase](https://firebase.google.com/) | [NS8link](https://github.com/geniusdynamics/ns8-pocketbase/) |

## 3) Design

| Category   | Company                       | Description                   |                                                    GitHub Stars                                                     |         Alternative to          |                         NS8link                          |
| :--------- | :---------------------------- | :---------------------------- | :-----------------------------------------------------------------------------------------------------------------: | :-----------------------------: | :------------------------------------------------------: |
| **Design** | [Penpot](https://penpot.app/) | Design & prototyping platform | [![GitHub Stars](https://img.shields.io/github/stars/penpot/penpot?style=social)](https://github.com/penpot/penpot) | [Figma](https://www.figma.com/) | [NS8link](https://github.com/geniusdynamics/ns8-penpot/) |

## 4) Digital Signature

| Category              | Company                            | Description                    |                                                          GitHub Stars                                                           |            Alternative to             |                           NS8link                           |
| :-------------------- | :--------------------------------- | :----------------------------- | :-----------------------------------------------------------------------------------------------------------------------------: | :-----------------------------------: | :---------------------------------------------------------: |
| **Digital Signature** | [DocuSeal](https://docuseal.co)    | Digital signing infrastructure | [![GitHub Stars](https://img.shields.io/github/stars/docusealco/docuseal?style=social)](https://github.com/docusealco/docuseal) | [DocuSign](https://www.docusign.com/) | [NS8link](https://github.com/geniusdynamics/ns8-docuseal/)  |
| **Digital Signature** | [Documenso](https://documenso.com) | Digital signing infrastructure | [![GitHub Stars](https://img.shields.io/github/stars/documenso/documenso?style=social)](https://github.com/documenso/documenso) | [DocuSign](https://www.docusign.com/) | [NS8link](https://github.com/geniusdynamics/ns8-documenso/) |
| **Digital Signature** | [OpenSign](https://www.opensignlabs.com/) | Document signing platform to prepare, send and sign documents | [![GitHub Stars](https://img.shields.io/github/stars/OpenSignLabs/OpenSign?style=social)](https://github.com/OpenSignLabs/OpenSign) | [DocuSign](https://www.docusign.com/) | [NS8link](https://github.com/geniusdynamics/ns8-opensign/) |

## 5) ERP & CRM

| Category | Company                                | Description                                                                                                        |                                                        GitHub Stars                                                         |                                        Alternative to                                         |                          NS8link                           |
| :------- | :------------------------------------- | :----------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------: | :--------------------------------------------------------: |
| **ERP**  | [Dolibarr](https://www.dolibarr.org/)  | Business management suite (ERP and CRM)                                                                            | [![GitHub Stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social)](https://github.com/Dolibarr/dolibarr) |          [Oracle Fusion ERP](https://www.oracle.com/erp), [Odoo](https://odoo.com/)           | [NS8link](https://github.com/geniusdynamics/ns8-dolibarr/) |
| **ERP**  | [ERPNext](https://erpnext.com)         | Agile, modern, module-based business management suite                                                              |    [![GitHub Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social)](https://github.com/frappe/erpnext)    | [SAP Business One](https://www.sap.com/products/business-one.html), [Odoo](https://odoo.com/) | [NS8link](https://github.com/geniusdynamics/ns8-erpnext/)  |
| **ERP** | [Frappe Press](https://frappe.io/cloud) | Hosting platform to manage Frappe and ERPNext sites, benches and servers | [![GitHub Stars](https://img.shields.io/github/stars/frappe/press?style=social)](https://github.com/frappe/press) | [Frappe Cloud](https://frappecloud.com/) | [NS8link](https://github.com/geniusdynamics/ns8-frappe-press/) |
| **CRM**  | [Monica HQ](https://www.monicahq.com/) | Open source personal CRM.                                                                                          |   [![GitHub Stars](https://img.shields.io/github/stars/monicahq/monica?style=social)](https://github.com/monicahq/monica)   |                                                                                               | [NS8link](https://github.com/geniusdynamics/ns8-erpnext/)  |
| **CRM**  | [GLPI](https://glpi-project.org/)      | The most complete open source service management software                                                          | [![GitHub Stars](https://img.shields.io/github/stars/glpi-project/glpi?style=social)](https://github.com/glpi-project/glpi) |                                                                                               |   [NS8link](https://github.com/geniusdynamics/ns8-glpi/)   |
| **CRM**  | [Espo CRM](https://www.espocrm.com/)   | web application that allows users to see, enter and evaluate all your company relationships regardless of the type |   [![GitHub Stars](https://img.shields.io/github/stars/espocrm/espocrm?style=social)](https://github.com/espocrm/espocrm)   |                                                                                               | [NS8link](https://github.com/geniusdynamics/ns8-espocrm/)  |
| **office** | [SuiteCRM](https://suitecrm.com/) | Open source CRM for sales, marketing and customer support with workflows and reporting. | [![GitHub Stars](https://img.shields.io/github/stars/SuiteCRM/SuiteCRM-Core?style=social)](https://github.com/SuiteCRM/SuiteCRM-Core) | | [NS8link](https://github.com/geniusdynamics/ns8-suitecrm/) |

## 6) Marketing

| Category                 | Company                           | Description                                                  |                                                      GitHub Stars                                                       |                                Alternative to                                |                         NS8link                          |
| :----------------------- | :-------------------------------- | :----------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------: | :------------------------------------------------------: |
| **Email Marketing**      | [Keila](https://www.keila.io/)    | Email newsletter tool                                        | [![GitHub Stars](https://img.shields.io/github/stars/pentacent/keila?style=social)](https://github.com/pentacent/keila) | [Mailchimp](https://mailchimp.com), [Sendinblue](https://www.sendinblue.com) | [NS8link](https://github.com/geniusdynamics/ns8-keila/)  |
| **Marketing Automation** | [Mautic](https://www.mautic.org/) | the World's Largest Open Source Marketing Automation Project |   [![GitHub Stars](https://img.shields.io/github/stars/mautic/mautic?style=social)](https://github.com/mautic/mautic)   |                                                                              | [NS8link](https://github.com/geniusdynamics/ns8-mautic/) |
| **Social Media** | [Mixpost](https://mixpost.app/) | Social media management tool to schedule posts, manage accounts and review their statistics | [![GitHub Stars](https://img.shields.io/github/stars/inovector/mixpost?style=social)](https://github.com/inovector/mixpost) | [Buffer](https://buffer.com/), [Hootsuite](https://www.hootsuite.com/) | [NS8link](https://github.com/geniusdynamics/ns8-mixpost/) |
| **SEO** | [OpenSEO](https://openseo.so/) | Open source SEO tool: keyword research, rank tracking, backlinks, site audits and AI visibility. | [![GitHub Stars](https://img.shields.io/github/stars/every-app/open-seo?style=social)](https://github.com/every-app/open-seo) | [Semrush](https://www.semrush.com/), [Ahrefs](https://ahrefs.com/) | [NS8link](https://github.com/geniusdynamics/ns8-openseo/) |

## 7) File Hosting

| Category         | Company                                 | Description                                                                                     |                                                                GitHub Stars                                                                 |                                 Alternative to                                 |                           NS8link                            |
| :--------------- | :-------------------------------------- | :---------------------------------------------------------------------------------------------- | :-----------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------: | :----------------------------------------------------------: |
| **File Hosting** | [Filestash](https://www.filestash.app/) | File manager that lets you manage your data anywhere                                            | [![GitHub Stars](https://img.shields.io/github/stars/mickael-kerjean/filestash?style=social)](https://github.com/mickael-kerjean/filestash) | [Dropbox](https://www.dropbox.com/), [Google Drive](https://drive.google.com/) | [NS8link](https://github.com/geniusdynamics/ns8-filestash/)  |
| **File Hosting** | [Spacedrive](https://spacedrive.com/)   | Cross-platform file manager, powered by a virtual distributed filesystem (VDFS) written in Rust |  [![GitHub Stars](https://img.shields.io/github/stars/spacedriveapp/spacedrive?style=social)](https://github.com/spacedriveapp/spacedrive)  | [Dropbox](https://www.dropbox.com/), [Google Drive](https://drive.google.com/) | [NS8link](https://github.com/geniusdynamics/ns8-spacedrive/) |
| **File Hosting** | [Chibisafe](https://chibisafe.app/) | File vault with fast chunked uploads, albums and share links | [![GitHub Stars](https://img.shields.io/github/stars/chibisafe/chibisafe?style=social)](https://github.com/chibisafe/chibisafe) | [WeTransfer](https://wetransfer.com/), [Imgur](https://imgur.com/) | [NS8link](https://github.com/geniusdynamics/ns8-chibisafe/) |

## 8) Form Building

| Category          | Company                               | Description                                                        |                                                            GitHub Stars                                                             |                                                          Alternative to                                                          |                           NS8link                            |
| :---------------- | :------------------------------------ | :----------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------: |
| **Form Building** | [Formbricks](https://formbricks.com/) | Build forms and manage submission data in one platform             | [![GitHub Stars](https://img.shields.io/github/stars/formbricks/formbricks?style=social)](https://github.com/formbricks/formbricks) | [Typeform](https://www.typeform.com/), [Google Forms](https://forms.google.com), [React Hook Form](https://react-hook-form.com/) | [NS8link](https://github.com/geniusdynamics/ns8-formbricks/) |
| **Form Building** | [Formio](https://form.io/)            | Form and data management platform for progressive web applications |         [![GitHub Stars](https://img.shields.io/github/stars/formio/formio?style=social)](https://github.com/formio/formio)         |                              [Vueform](https://vueform.com/), [Typeform](https://www.typeform.com/)                              |   [NS8link](https://github.com/geniusdynamics/ns8-formio/)   |
| **Form Building** | [LimeSurvey](https://www.limesurvey.org/) | Online survey tool | [![GitHub Stars](https://img.shields.io/github/stars/LimeSurvey/LimeSurvey?style=social)](https://github.com/LimeSurvey/LimeSurvey) | [SurveyMonkey](https://www.surveymonkey.com/), [Typeform](https://www.typeform.com/) | [NS8link](https://github.com/geniusdynamics/ns8-limesurvey/) |
| **Form Building** | [OpnForm](https://opnform.com/) | Form builder to create forms and share them anywhere, without code | [![GitHub Stars](https://img.shields.io/github/stars/OpnForm/OpnForm?style=social)](https://github.com/OpnForm/OpnForm) | [Typeform](https://www.typeform.com/), [Google Forms](https://www.google.com/forms/about/) | [NS8link](https://github.com/geniusdynamics/ns8-opnform/) |
| **office** | [KoboToolbox](https://www.kobotoolbox.org/) | Build forms and collect field data, including offline collection and data export. | [![GitHub Stars](https://img.shields.io/github/stars/kobotoolbox/kpi?style=social)](https://github.com/kobotoolbox/kpi) | | [NS8link](https://github.com/geniusdynamics/ns8-kobotoolbox/) |

## 9) Market SAAS

| Category           | Company                | Description                                           |                                                     GitHub Stars                                                      |       Alternative to        |                        NS8link                        |
| :----------------- | :--------------------- | :---------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------: | :-------------------------: | :---------------------------------------------------: |
| **Marketing SaaS** | [Dub](https://dub.sh/) | Open-source Bitly alternative with built-in analytics | [![GitHub Stars](https://img.shields.io/github/stars/steven-tey/dub?style=social)](https://github.com/steven-tey/dub) | [Bitly](https://bitly.com/) | [NS8link](https://github.com/geniusdynamics/ns8-dub/) |

## 10) Messaging

| Category      | Company                               | Description                                      |                                                                   GitHub Stars                                                                    |       Alternative to        |                           NS8link                            |
| :------------ | :------------------------------------ | :----------------------------------------------- | :-----------------------------------------------------------------------------------------------------------------------------------------------: | :-------------------------: | :----------------------------------------------------------: |
| **Messaging** | [Element](https://element.io/)        | Enterprise communication platform                |        [![GitHub Stars](https://img.shields.io/github/stars/vector-im/element-web?style=social)](https://github.com/vector-im/element-web)        | [Slack](https://slack.com/) |  [NS8link](https://github.com/geniusdynamics/ns8-element/)   |
| **Messaging** | [Mattermost](https://mattermost.com/) | Enterprise communication platform for developers | [![GitHub Stars](https://img.shields.io/github/stars/mattermost/mattermost-server?style=social)](https://github.com/mattermost/mattermost-server) | [Slack](https://slack.com/) | [NS8link](https://github.com/geniusdynamics/ns8-mattermost/) |
| **Messaging** | [Rocket.chat](https://rocket.chat/)   | Enterprise communication platform                |       [![GitHub Stars](https://img.shields.io/github/stars/RocketChat/Rocket.Chat?style=social)](https://github.com/RocketChat/Rocket.Chat)       | [Slack](https://slack.com/) | [NS8link](https://github.com/geniusdynamics/ns8-rocketchat/) |
| **Messaging** | [Zusam](https://github.com/zusam/zusam) | Private forums for groups of friends and family | [![GitHub Stars](https://img.shields.io/github/stars/zusam/zusam?style=social)](https://github.com/zusam/zusam) | [Facebook Groups](https://www.facebook.com/groups/) | [NS8link](https://github.com/geniusdynamics/ns8-zusam/) |
| **Communication** | [KumoMTA](https://kumomta.com/) | High-performance mail transfer agent for outbound and inbound delivery, smarthost and relay, managed from NS8. | [![GitHub Stars](https://img.shields.io/github/stars/KumoCorp/kumomta?style=social)](https://github.com/KumoCorp/kumomta) | | [NS8link](https://github.com/geniusdynamics/ns8-kumomta/) |
| **communication** | [Mailcow](https://mailcow.email/) | Mail server suite with SMTP, IMAP, webmail, spam filtering and multi-domain administration. | [![GitHub Stars](https://img.shields.io/github/stars/mailcow/mailcow-dockerized?style=social)](https://github.com/mailcow/mailcow-dockerized) | | [NS8link](https://github.com/geniusdynamics/ns8-mailcow/) |
| **Communication** | [parsedmarc](https://domainaware.github.io/parsedmarc/) | DMARC aggregate, forensic and SMTP TLS report analysis with multi-tenant OpenSearch and Grafana dashboards. | [![GitHub Stars](https://img.shields.io/github/stars/domainaware/parsedmarc?style=social)](https://github.com/domainaware/parsedmarc) | | [NS8link](https://github.com/geniusdynamics/ns8-parsedmarc/) |
| **Communication** | [CheckDMARC](https://domainaware.github.io/checkdmarc/) | Email-domain DNS checks, an HTTP API, scheduled monitoring, and NS8 cluster metrics. | [![GitHub Stars](https://img.shields.io/github/stars/domainaware/checkdmarc?style=social)](https://github.com/domainaware/checkdmarc) | | [NS8link](https://github.com/geniusdynamics/ns8-checkdmarc/) |
| **Communication** | [Carbonio CE](https://www.zextras.com/carbonio-community-edition/) | Mail and collaboration server; unofficial NS8 module | [![GitHub Stars](https://img.shields.io/github/stars/Zextras/carbonio?style=social)](https://github.com/Zextras/carbonio) | | [NS8link](https://github.com/geniusdynamics/ns8-carbonio/) |
| **Communication** | [Carbonio CE edge proxy](https://www.zextras.com/carbonio-community-edition/) | Additional entry point for a Carbonio CE multi-server installation; requires the main server | [![GitHub Stars](https://img.shields.io/github/stars/Zextras/carbonio?style=social)](https://github.com/Zextras/carbonio) | | [NS8link](https://github.com/geniusdynamics/ns8-carbonio-proxy/) |
| **Communication** | [Inbuxa Server](https://docs.inbuxa.org/) | Mail, calendars, contacts and files with JMAP, SMTP and optional legacy mail protocols. | [![GitHub Stars](https://img.shields.io/github/stars/inbuxa/inbuxa-server?style=social)](https://github.com/inbuxa/inbuxa-server) | | [NS8link](https://github.com/geniusdynamics/ns8-inbuxa-server/) |
| **Communication** | [Inbuxa Admin](https://git.coffeylabs.org/inbuxa/inbuxa-admin) | Web console for administering an Inbuxa mail server. | | | [NS8link](https://github.com/geniusdynamics/ns8-inbuxa-admin/) |
| **Communication** | [Inbuxa Webmail](https://docs.inbuxa.org/install/webmail/) | Webmail for Inbuxa and compatible JMAP mail servers with OAuth sign-in. | | | [NS8link](https://github.com/geniusdynamics/ns8-inbuxa-webmail/) |
| **Security** | [Rspamd](https://rspamd.com/) | Shared, private spam scanner for NS8 mail providers, with optional ClamAV inspection. | [![GitHub Stars](https://img.shields.io/github/stars/rspamd/rspamd?style=social)](https://github.com/rspamd/rspamd) | | [NS8link](https://github.com/geniusdynamics/ns8-rspamd/) |
| **Security** | [ClamAV](https://www.clamav.net/) | Shared malware scanner for authorized NS8 mail services over the cluster's private network. | [![GitHub Stars](https://img.shields.io/github/stars/Cisco-Talos/clamav?style=social)](https://github.com/Cisco-Talos/clamav) | | [NS8link](https://github.com/geniusdynamics/ns8-clamav/) |
| **Event Streaming** | [Apache Kafka](https://kafka.apache.org/) | Event streaming for other modules, with SCRAM client authentication, ACLs, a NATS JetStream bridge, an S3 archive and a Kafbat UI dashboard | [![GitHub Stars](https://img.shields.io/github/stars/apache/kafka?style=social)](https://github.com/apache/kafka) | [Apache Pulsar](https://pulsar.apache.org/), [Redpanda](https://redpanda.com/), [RabbitMQ](https://www.rabbitmq.com/) | [NS8link](https://github.com/geniusdynamics/ns8-kafka/) |
| **Messaging** | [NATS](https://nats.io/) | Messaging server with JetStream persistence for other modules, such as real-time KumoMTA delivery events, and a NUI dashboard behind single sign-on | [![GitHub Stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social)](https://github.com/nats-io/nats-server) | [RabbitMQ](https://www.rabbitmq.com/), [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/) | [NS8link](https://github.com/geniusdynamics/ns8-nats/) |

## 11) No Code Database

| Category             | Company                           | Description                               |                                                        GitHub Stars                                                         |          Alternative to           |                          NS8link                           |
| :------------------- | :-------------------------------- | :---------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------: | :-------------------------------: | :--------------------------------------------------------: |
| **No-code Database** | [NocoDB](https://www.nocodb.com/) | No-code database and Airtable alternative |     [![GitHub Stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social)](https://github.com/nocodb/nocodb)     | [Airtable](https://airtable.com/) |  [NS8link](https://github.com/geniusdynamics/ns8-nocodb/)  |
| **No-code Database** | [Seatable](https://seatable.io/)  | Spreadsheet with database functionalities | [![GitHub Stars](https://img.shields.io/github/stars/seatable/seatable?style=social)](https://github.com/seatable/seatable) | [Airtable](https://airtable.com/) | [NS8link](https://github.com/geniusdynamics/ns8-seatable/) |
| **No-code Database** | [Grist](https://www.getgrist.com/) | Relational spreadsheet that combines the flexibility of a spreadsheet with the robustness of a database | [![GitHub Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social)](https://github.com/gristlabs/grist-core) | [Airtable](https://www.airtable.com/), [Google Sheets](https://www.google.com/sheets/about/) | [NS8link](https://github.com/geniusdynamics/ns8-grist/) |

## 12) Note Taking

| Category       | Company                                | Description                                                         |                                                      GitHub Stars                                                       |                                                   Alternative to                                                   |                          NS8link                          |
| :------------- | :------------------------------------- | :------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------: |
| **Notetaking** | [Logseq](https://logseq.com/)          | Platform for knowledge management, note-taking, and task management |   [![GitHub Stars](https://img.shields.io/github/stars/logseq/logseq?style=social)](https://github.com/logseq/logseq)   | [Evernote](https://evernote.com/), [OneNote](https://www.onenote.com/), [Roam Research](https://roamresearch.com/) | [NS8link](https://github.com/geniusdynamics/ns8-logseq/)  |
| **Notetaking** | [Outline](https://www.getoutline.com/) | Wiki and knowledge base                                             | [![GitHub Stars](https://img.shields.io/github/stars/outline/outline?style=social)](https://github.com/outline/outline) |                                            [Notion](https://notion.so)                                             | [NS8link](https://github.com/geniusdynamics/ns8-outline/) |
| **Notetaking** | [Flatnotes](https://github.com/dullage/flatnotes) | Note-taking app that stores notes as plain Markdown files, with search and tags | [![GitHub Stars](https://img.shields.io/github/stars/dullage/flatnotes?style=social)](https://github.com/dullage/flatnotes) | [Evernote](https://evernote.com/), [Google Keep](https://keep.google.com/) | [NS8link](https://github.com/geniusdynamics/ns8-flatnotes/) |
| **Notetaking** | [Colanode](https://colanode.com/) | Team workspace for chat, documents and tasks | [![GitHub Stars](https://img.shields.io/github/stars/colanode/colanode?style=social)](https://github.com/colanode/colanode) | [Slack](https://slack.com/), [Notion](https://www.notion.so/) | [NS8link](https://github.com/geniusdynamics/ns8-colanode/) |

## 13) Passwords

| Category             | Company                                     | Description                                                                                                                                                       |                                                                GitHub Stars                                                                 |           Alternative to            |                             NS8link                              |
| :------------------- | :------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-----------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------: | :--------------------------------------------------------------: |
| **Password Manager** | [VaultWarden](https://vaultwarden.co/)      | Password manager for teams and individuals                                                                                                                        |   [![GitHub Stars](https://img.shields.io/github/stars/dani-garcia/vaultwarden?style=social)](https://github.com/dani-garcia/vaultwarden)   | [1Password](https://1password.com/) |  [NS8link](https://github.com/geniusdynamics/ns8-vaultwarden/)   |
| **Password**         | [Password Pusher](https://docs.pwpush.com/) | Securely share sensitive information with automatic expiration & deletion after a set number of views or duration. Track who, what and when with full audit logs. | [![GitHub Stars](https://img.shields.io/github/stars/pglombardo/PasswordPusher?style=social)](https://github.com/pglombardo/PasswordPusher) |                                     | [NS8link](https://github.com/geniusdynamics/ns8-passwordpusher/) |
| **Password** | [PasteVault](https://pastevault.dev/) | Encrypted paste service to share text and code snippets with optional expiry | [![GitHub Stars](https://img.shields.io/github/stars/arc53/pastevault?style=social)](https://github.com/arc53/pastevault) | [Pastebin](https://pastebin.com/) | [NS8link](https://github.com/geniusdynamics/ns8-pastevault/) |
| **Secrets Manager**  | [OpenBao](https://openbao.org/)             | Secrets manager to store and control access to tokens, passwords, certificates and encryption keys. Open source fork of HashiCorp Vault with Raft storage, PKI, audit log and LDAP/AD login. Release [1.0.1](https://github.com/geniusdynamics/ns8-openbao/releases/tag/1.0.1) | [![GitHub Stars](https://img.shields.io/github/stars/openbao/openbao?style=social)](https://github.com/openbao/openbao) | [HashiCorp Vault](https://www.vaultproject.io/), [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) | [NS8link](https://github.com/geniusdynamics/ns8-openbao/) |
| **Secrets Manager** | [Infisical](https://infisical.com/) | Platform to manage application configuration and secrets across your team and infrastructure | [![GitHub Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social)](https://github.com/Infisical/infisical) | [HashiCorp Vault](https://www.vaultproject.io/), [Doppler](https://www.doppler.com/) | [NS8link](https://github.com/geniusdynamics/ns8-infisical/) |

## 14) Project Management

| Category               | Company                        | Description                                     |                                                                     GitHub Stars                                                                      |                                                                Alternative to                                                                |                          NS8link                          |
| :--------------------- | :----------------------------- | :---------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------: |
| **Project Management** | [Plane](https://plane.so/)     | Alternative to Linear, JIRA, Trello, and Height |                [![GitHub Stars](https://img.shields.io/github/stars/makeplane/plane?style=social)](https://github.com/makeplane/plane)                | [Linear](https://linear.app/), [JIRA](https://www.atlassian.com/software/jira), [Trello](https://trello.com/), [Height](https://height.app/) |  [NS8link](https://github.com/geniusdynamics/ns8-plane/)  |
| **Project Management** | [Taiga](https://www.taiga.io/) | Project management software                     | [![GitHub Stars](https://img.shields.io/github/stars/kaleidos-ventures/taiga-docker?style=social)](https://github.com/kaleidos-ventures/taiga-docker) |                 [Asana](https://asana.com/), [Trello](https://trello.com/), [JIRA](https://www.atlassian.com/software/jira)                  |  [NS8link](https://github.com/geniusdynamics/ns8-taiga/)  |
| **Project Management** | [Vikunja](https://vikunja.io/) | To-do app to organize your next project         |                 [![GitHub Stars](https://img.shields.io/github/stars/go-vikunja/api?style=social)](https://github.com/go-vikunja/api)                 |                           [Todoist](https://todoist.com), [Trello](https://trello.com), [Asana](https://asana.com)                           | [NS8link](https://github.com/geniusdynamics/ns8-vikunja/) |
| **Project Management** | [WeKan](https://wekan.fi/) | Kanban board for task management | [![GitHub Stars](https://img.shields.io/github/stars/wekan/wekan?style=social)](https://github.com/wekan/wekan) | [Trello](https://trello.com/) | [NS8link](https://github.com/geniusdynamics/ns8-wekan/) |
| **Project Management** | [Leantime](https://leantime.io/) | Project management suite with tasks, timelines, goals and time tracking | [![GitHub Stars](https://img.shields.io/github/stars/Leantime/leantime?style=social)](https://github.com/Leantime/leantime) | [Asana](https://asana.com/), [Monday](https://monday.com/) | [NS8link](https://github.com/geniusdynamics/ns8-leantime/) |

## 15) PAAS(Platform As A Service)

| Category | Company                        | Description                      |                                                         GitHub Stars                                                          |          Alternative to           |                          NS8link                          |
| :------- | :----------------------------- | :------------------------------- | :---------------------------------------------------------------------------------------------------------------------------: | :-------------------------------: | :-------------------------------------------------------: |
| **PaaS** | [Coolify](https://coolify.io/) | Self-hostable Heroku alternative | [![GitHub Stars](https://img.shields.io/github/stars/coollabsio/coolify?style=social)](https://github.com/coollabsio/coolify) | [Heroku](https://www.heroku.com/) | [NS8link](https://github.com/geniusdynamics/ns8-coolify/) |
| **PaaS** | [OpenShip](https://openship.io/) | Self-hosted deployment platform to build, deploy and run apps and databases on your own servers, with a web dashboard, CLI/API, optional mail hosting and per-domain routing | [![GitHub Stars](https://img.shields.io/github/stars/oblien/openship?style=social)](https://github.com/oblien/openship) | [Heroku](https://www.heroku.com/), [Coolify](https://coolify.io/) | [NS8link](https://github.com/geniusdynamics/ns8-openship/) |

## 16) Scheduling

| Category       | Company                     | Description                                        |                                                        GitHub Stars                                                         |          Alternative to           |                        NS8link                        |
| :------------- | :-------------------------- | :------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------: | :-------------------------------: | :---------------------------------------------------: |
| **Scheduling** | [Cal.com](https://cal.com/) | Scheduling infrastructure, alternative to Calendly | [![GitHub Stars](https://img.shields.io/github/stars/calendso/calendso?style=social)](https://github.com/calendso/calendso) | [Calendly](https://calendly.com/) | [NS8link](https://github.com/geniusdynamics/ns8-cal/) |

## 17) Video Conferencing

| Category               | Company                         | Description                                        |                                                             GitHub Stars                                                              |                        Alternative to                         |                          NS8link                          |
| :--------------------- | :------------------------------ | :------------------------------------------------- | :-----------------------------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------: | :-------------------------------------------------------: |
| **Video Conferencing** | [Jitsi](https://jitsi.org/meet) | Video conferences platform and SDK                 |       [![GitHub Stars](https://img.shields.io/github/stars/jitsi/jitsi-meet?style=social)](https://github.com/jitsi/jitsi-meet)       |                   [Zoom](https://zoom.us/)                    |  [NS8link](https://github.com/geniusdynamics/ns8-jitsi/)  |
| **Video Conferencing** | [LiveKit](https://livekit.io/)  | SFU and SDKs for high-performance, scalable WebRTC | [![GitHub Stars](https://img.shields.io/github/stars/livekit/livekit-server?style=social)](https://github.com/livekit/livekit-server) | [Twilio](https://www.twilio.com/), [Agora](https://agora.io/) | [NS8link](https://github.com/geniusdynamics/ns8-livekit/) |

## 18) Web Analytics

| Category          | Company                            | Description                  |                                                          GitHub Stars                                                           |                  Alternative to                   |                           NS8link                           |
| :---------------- | :--------------------------------- | :--------------------------- | :-----------------------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------: | :---------------------------------------------------------: |
| **Web Analytics** | [Matomo](https://matomo.org/)      | Google Analytics alternative |   [![GitHub Stars](https://img.shields.io/github/stars/matomo-org/matomo?style=social)](https://github.com/matomo-org/matomo)   | [Google Analytics](https://analytics.google.com/) |  [NS8link](https://github.com/geniusdynamics/ns8-matomo/)   |
| **Web Analytics** | [Plausible](https://plausible.io/) | Google Analytics alternative | [![GitHub Stars](https://img.shields.io/github/stars/plausible/analytics?style=social)](https://github.com/plausible/analytics) | [Google Analytics](https://analytics.google.com/) | [NS8link](https://github.com/geniusdynamics/ns8-plausible/) |
| **Web Analytics** | [Swetrix](https://swetrix.com)     | Google Analytics alternative | [![GitHub Stars](https://img.shields.io/github/stars/Swetrix/swetrix-api?style=social)](https://github.com/Swetrix/swetrix-api) | [Google Analytics](https://analytics.google.com/) |  [NS8link](https://github.com/geniusdynamics/ns8-swetrix/)  |
| **Web Analytics** | [Umami](https://umami.is)          | Google Analytics alternative |       [![GitHub Stars](https://img.shields.io/github/stars/mikecao/umami?style=social)](https://github.com/mikecao/umami)       | [Google Analytics](https://analytics.google.com/) |   [NS8link](https://github.com/geniusdynamics/ns8-umami/)   |
| **Business Intelligence** | [Metabase](https://www.metabase.com/) | Analytics and dashboards to let your company explore data on their own | [![GitHub Stars](https://img.shields.io/github/stars/metabase/metabase?style=social)](https://github.com/metabase/metabase) | [Tableau](https://www.tableau.com/), [Power BI](https://www.microsoft.com/power-platform/products/power-bi) | [NS8link](https://github.com/geniusdynamics/ns8-metabase/) |
| **Business Intelligence** | [Apache Superset](https://superset.apache.org/) | Data exploration and visualization platform with interactive dashboards and SQL | [![GitHub Stars](https://img.shields.io/github/stars/apache/superset?style=social)](https://github.com/apache/superset) | [Tableau](https://www.tableau.com/), [Power BI](https://www.microsoft.com/power-platform/products/power-bi) | [NS8link](https://github.com/geniusdynamics/ns8-superset/) |

## 19) Workflow Automation

| Category                | Company                                      | Description                                                                              |                                                                GitHub Stars                                                                 |                                            Alternative to                                            |                            NS8link                             |
| :---------------------- | :------------------------------------------- | :--------------------------------------------------------------------------------------- | :-----------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------: | :------------------------------------------------------------: |
| **Workflow Automation** | [Activepieces](https://www.activepieces.com) | No-code business automation tool                                                         | [![GitHub Stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social)](https://github.com/activepieces/activepieces) |                     [Zapier](https://www.zapier.com/), [Tray](https://tray.io/)                      | [NS8link](https://github.com/geniusdynamics/ns8-activepieces/) |
| **Workflow Automation** | [N8N](https://n8n.io/)                       | Node-based workflow automation tool for developers                                       |                [![GitHub Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social)](https://github.com/n8n-io/n8n)                |                                    [Zapier](https://zapier.com/)                                     |     [NS8link](https://github.com/geniusdynamics/ns8-n8n/)      |
| **Workflow Automation** | [Apache Airflow](https://airflow.apache.org/) | Platform to author, schedule and monitor workflows defined as Python DAGs | [![GitHub Stars](https://img.shields.io/github/stars/apache/airflow?style=social)](https://github.com/apache/airflow) | [AWS Step Functions](https://aws.amazon.com/step-functions/) | [NS8link](https://github.com/geniusdynamics/ns8-airflow/) |
| **Workflow Automation** | [Windmill](https://www.windmill.dev/) | Platform to build internal tools, workflows and scripts in Python, TypeScript, Go and other languages | [![GitHub Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social)](https://github.com/windmill-labs/windmill) | [Retool](https://retool.com/), [Zapier](https://zapier.com/) | [NS8link](https://github.com/geniusdynamics/ns8-windmill/) |
| **Workflow Automation** | [Pipedream](https://pipedream.com/)          | Workflow automation and API integration platform                                         |     [![GitHub Stars](https://img.shields.io/github/stars/PipedreamHQ/pipedream?style=social)](https://github.com/PipedreamHQ/pipedream)     |               [Zapier](https://zapier.com/), [Integromat](https://www.integromat.com/)               |  [NS8link](https://github.com/geniusdynamics/ns8-pipedream/)   |
| **Workflow Automation** | [Temporal](https://temporal.io/)             | Workflows as code platform                                                               |       [![GitHub Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social)](https://github.com/temporalio/temporal)       | [Airflow](https://airflow.apache.org/), [AWS Step Functions](https://aws.amazon.com/step-functions/) |   [NS8link](https://github.com/geniusdynamics/ns8-temporal/)   |
| **Workflow Automation** | [Semaphore UI](https://semaphoreui.com/)     | Effortlessly manage the tasks with a modern, intuitive interface built for DevOps teams. |    [![GitHub Stars](https://img.shields.io/github/stars/tsemaphoreui/semaphore?style=social)](https://github.com/semaphoreui/semaphore)     |                                                                                                      | [NS8link](https://github.com/geniusdynamics/ns8-semaphoreui/)  |

## 20) Database

| Category     | Company                                | Description |                                                          GitHub Stars                                                           |                               Alternative to                               |                           NS8link                           |
| :----------- | :------------------------------------- | :---------- | :-----------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------: | :---------------------------------------------------------: |
| **Database** | [SurrealDB](https://surrealdb.com/)    | Database    | [![GitHub Stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social)](https://github.com/surrealdb/surrealdb) | [PostgresDB](https://www.postgresql.org/), [MariaDB](https://mariadb.org/) | [NS8link](https://github.com/geniusdynamics/ns8-surrealdb/) |
| **Database** | [CouchDB](https://couchdb.apache.org/) | Database    |   [![GitHub Stars](https://img.shields.io/github/stars/apache/couchdb?style=social)](https://github.com/surrealdb/surrealdb)    | [PostgresDB](https://www.postgresql.org/), [MariaDB](https://mariadb.org/) |  [NS8link](https://github.com/geniusdynamics/ns8-couchdb/)  |
| **Database** | [Valkey](https://valkey.io/) | Key-value store for NS8 modules, standalone or as a highly available cluster across nodes | [![GitHub Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social)](https://github.com/valkey-io/valkey) | [Redis](https://redis.io/) | [NS8link](https://github.com/geniusdynamics/ns8-valkey/) |
| **Object Storage** | [SeaweedFS](https://github.com/seaweedfs/seaweedfs) | S3 object storage for other modules: bucket-scoped client keys, an optional public endpoint, an Iceberg catalog and an admin dashboard behind single sign-on | [![GitHub Stars](https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social)](https://github.com/seaweedfs/seaweedfs) | [MinIO](https://min.io/), [Ceph](https://ceph.io/) | [NS8link](https://github.com/geniusdynamics/ns8-seaweedfs/) |
| **Object Storage** | [Garage](https://garagehq.deuxfleurs.fr/) | S3-compatible distributed object store for self-hosted deployments, with a web admin UI and an automatically applied single-node layout | [![GitHub Stars](https://img.shields.io/github/stars/deuxfleurs-org/garage?style=social)](https://github.com/deuxfleurs-org/garage) | [MinIO](https://min.io/), [Ceph](https://ceph.io/) | [NS8link](https://github.com/geniusdynamics/ns8-garage/) |
| **Search & Analytics** | [OpenSearch](https://opensearch.org/) | Distributed search and analytics engine with OpenSearch Dashboards as its web interface, the security plugin enabled and optional single sign-on | [![GitHub Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social)](https://github.com/opensearch-project/OpenSearch) | [Elasticsearch](https://www.elastic.co/) | [NS8link](https://github.com/geniusdynamics/ns8-opensearch/) |

## 21) Documents And Files

| Category              | Company                                                | Description                                                                       |                                                                  GitHub Stars                                                                   |                    Alternative to                     |                            NS8link                            |
| :-------------------- | :----------------------------------------------------- | :-------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------: | :-----------------------------------------------------------: |
| **Documents & Files** | [Striling PDF](https://stirlingtools.com/)             | Your locally hosted one-stop-shop for all your PDF needs.                         | [![GitHub Stars](https://img.shields.io/github/stars/Stirling-Tools/Stirling-PDF?style=social)](https://github.com/Stirling-Tools/Stirling-PDF) | [Adobe Acrobat Reader](https://get.adobe.com/reader/) | [NS8link](https://github.com/geniusdynamics/ns8-Stirling-PDF) |
| **Books**             | [Calibre](https://calibre-ebook.com/)                  | Calibre is a powerful and easy to use e-book manager.                             |          [![GitHub Stars](https://img.shields.io/github/stars/kovidgoyal/calibre?style=social)](https://github.com/kovidgoyal/calibre)          |                                                       |   [NS8link](https://github.com/geniusdynamics/ns8-calibre)    |
| **Books**             | [Calibre-web](https://github.com/janeczku/calibre-web) | Web app for browsing, reading and downloading eBooks stored in a Calibre database |        [![GitHub Stars](https://img.shields.io/github/stars/janeczku/calibre-web?style=social)](https://github.com/janeczku/calibre-web)        |                                                       | [NS8link](https://github.com/geniusdynamics/ns8-calibre-web)  |

## 22) List manager

| Category         | Company                            | Description                                     |                                                     GitHub Stars                                                      |         Alternative to         |                          NS8link                          |
| :--------------- | :--------------------------------- | :---------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------: | :----------------------------: | :-------------------------------------------------------: |
| **List Manager** | [List Monk](https://listmonk.app/) | Self-hosted newsletter and mailing list manager | [![GitHub Stars](https://img.shields.io/github/stars/knadh/listmonk?style=social)](https://github.com/knadh/listmonk) | [Keila](https://www.keila.io/) | [NS8link](https://github.com/geniusdynamics/ns8-listmonk) |

## 23) Finance

| Category    | Company                                    | Description                                                                                                                   |                                                              GitHub Stars                                                               | Alternative to |                           NS8link                           |
| :---------- | :----------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------: | :------------: | :---------------------------------------------------------: |
| **Finance** | [Fireflyiii](https://www.firefly-iii.org/) | A free and open source personal finance manager                                                                               | [![GitHub Stars](https://img.shields.io/github/stars/firefly-iii/firefly-iii?style=social)](https://github.com/firefly-iii/firefly-iii) |                | [NS8link](https://github.com/geniusdynamics/ns8-fireflyiii) |
| **Finance** | [Wallos](https://wallosapp.com/)           | Open-Source Personal Subscription Tracker                                                                                     |           [![GitHub Stars](https://img.shields.io/github/stars/ellite/Wallos?style=social)](https://github.com/ellite/Wallos)           |                |   [NS8link](https://github.com/geniusdynamics/ns8-wallos)   |
| **Finance** | [Maybe](https://maybe.co/)                 | Maybe is a open-source OS for your personal finances Chart built by a small team Maybe Team alongside an incredible community |     [![GitHub Stars](https://img.shields.io/github/stars/maybe-finance/maybe?style=social)](https://github.com/maybe-finance/maybe)     |                |   [NS8link](https://github.com/geniusdynamics/ns8-maybe)    |
| **Finance** | [SolidInvoice](https://solidinvoice.co/) | Invoicing application to manage clients, quotes, invoices and payments | [![GitHub Stars](https://img.shields.io/github/stars/SolidInvoice/SolidInvoice?style=social)](https://github.com/SolidInvoice/SolidInvoice) | [FreshBooks](https://www.freshbooks.com/), [QuickBooks](https://quickbooks.intuit.com/) | [NS8link](https://github.com/geniusdynamics/ns8-solidinvoice/) |
| **Finance** | [Bigcapital](https://bigcapital.app/) | Online accounting software, built to automate business financial processes | [![GitHub Stars](https://img.shields.io/github/stars/bigcapitalhq/bigcapital?style=social)](https://github.com/bigcapitalhq/bigcapital) | [QuickBooks](https://quickbooks.intuit.com/), [Xero](https://www.xero.com/) | [NS8link](https://github.com/geniusdynamics/ns8-bigcapital/) |
| **Finance** | [Invoice Ninja](https://invoiceninja.com/) | Invoicing platform to create quotes and invoices, track expenses and accept payments | [![GitHub Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social)](https://github.com/invoiceninja/invoiceninja) | [FreshBooks](https://www.freshbooks.com/), [QuickBooks](https://quickbooks.intuit.com/) | [NS8link](https://github.com/geniusdynamics/ns8-invoiceninja/) |
| **Billing** | [ClientFence](https://clientfence.com/) | Billing and client management for hosting businesses: invoices, payments, orders, domains, hosting accounts and support tickets in one client area | [![GitHub Stars](https://img.shields.io/github/stars/cPFence/clientfence?style=social)](https://github.com/cPFence/clientfence) | [WHMCS](https://www.whmcs.com/) | [NS8link](https://github.com/geniusdynamics/ns8-clientfence/) |

## 24) HR

| Category | Company                                           | Description                                                             |                                                                      GitHub Stars                                                                       |         Alternative to          |                             NS8link                              |
| :------- | :------------------------------------------------ | :---------------------------------------------------------------------- | :-----------------------------------------------------------------------------------------------------------------------------------------------------: | :-----------------------------: | :--------------------------------------------------------------: |
| **HR**   | [Chief On Boarding](https://chiefonboarding.com/) | ChiefOnboarding is a free and open source employee onboarding platform. | [![GitHub Stars](https://img.shields.io/github/stars/chiefonboarding/ChiefOnboarding?style=social)](https://github.com/chiefonboarding/ChiefOnboarding) | [MintHCM](https://minthcm.org/) | [NS8link](https://github.com/geniusdynamics/ns8-chiefonboarding) |
| **HR** | [MintHCM](https://minthcm.org/) | Human capital management system for employees, recruitment, leave and company records | [![GitHub Stars](https://img.shields.io/github/stars/minthcm/minthcm?style=social)](https://github.com/minthcm/minthcm) | [BambooHR](https://www.bamboohr.com/), [Workday](https://www.workday.com/) | [NS8link](https://github.com/geniusdynamics/ns8-minthcm/) |

## 25) Documentation & Wiki

| Category          | Company                                    | Description                                                          |                                                             GitHub Stars                                                              |                               Alternative to                               |                          NS8link                           |
| :---------------- | :----------------------------------------- | :------------------------------------------------------------------- | :-----------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------: | :--------------------------------------------------------: |
| **Documentation** | [Docmost](https://docmost.com/)            | Open-source collaborative wiki and documentation software            |        [![GitHub Stars](https://img.shields.io/github/stars/docmost/docmost?style=social)](https://github.com/docmost/docmost)        | [Notion](https://www.notion.so/) [Confluence](https://www.confluence.com/) |  [NS8link](https://github.com/geniusdynamics/ns8-docmost)  |
| **Documentation** | [Bookstack](https://www.bookstackapp.com/) | A platform for storing and organising information and documentation. | [![GitHub Stars](https://img.shields.io/github/stars/BookStackApp/BookStack?style=social)](https://github.com/BookStackApp/BookStack) |                                                                            | [NS8link](https://github.com/geniusdynamics/ns8-bookstack) |

## 26) Tools

| Category      | Company                               | Description                                                                                                   |                                                            GitHub Stars                                                             |                         Alternative to                          |                           NS8link                           |
| :------------ | :------------------------------------ | :------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------: | :---------------------------------------------------------: |
| **Security** | [SOCFortress CoPilot](https://github.com/socfortress/CoPilot) | Unified security operations with connectors for Wazuh, Graylog, Velociraptor and other SOC tools. | [![GitHub Stars](https://img.shields.io/github/stars/socfortress/CoPilot?style=social)](https://github.com/socfortress/CoPilot) | | [NS8link](https://github.com/geniusdynamics/ns8-copilot/) |
| **Tools**     | [IT Tools](https://it-tools.tech/)    | Useful tools for developer and people working in IT                                                           |   [![GitHub Stars](https://img.shields.io/github/stars/CorentinTh/it-tools?style=social)](https://github.com/CorentinTh/it-tools)   |                                                                 |  [NS8link](https://github.com/geniusdynamics/ns8-ittools)   |
| **monitoring** | [Tactical RMM](https://tacticalrmm.com/) | Remote monitoring and management with remote access, automated checks and patch management. | [![GitHub Stars](https://img.shields.io/github/stars/amidaware/tacticalrmm?style=social)](https://github.com/amidaware/tacticalrmm) | | [NS8link](https://github.com/geniusdynamics/ns8-tacticalrmm/) |
| **Tools**     | [Gitea](https://about.gitea.com/)     | Private, Fast, Reliable DevOps Platform                                                                       |        [![GitHub Stars](https://img.shields.io/github/stars/go-gitea/gitea?style=social)](https://github.com/go-gitea/gitea)        | [Github](https://github.com/) [Gitlab](https://www.gitlab.com/) |   [NS8link](https://github.com/geniusdynamics/ns8-gitea)    |
| **Tools** | [Coder](https://coder.com/) | Cloud development environments, created from templates and reached from the browser or your IDE | [![GitHub Stars](https://img.shields.io/github/stars/coder/coder?style=social)](https://github.com/coder/coder) | [GitHub Codespaces](https://github.com/features/codespaces), [Gitpod](https://www.gitpod.io/) | [NS8link](https://github.com/geniusdynamics/ns8-coder/) |
| **Bookmarks** | [Linkwarden](https://linkwarden.app/) | Self-hosted collaborative bookmark manager to collect, organize, and preserve webpages, articles, and more... | [![GitHub Stars](https://img.shields.io/github/stars/linkwarden/linkwarden?style=social)](https://github.com/linkwarden/linkwarden) |                                                                 | [NS8link](https://github.com/geniusdynamics/ns8-linkwarden) |
| **Tools**     | [NTFY](https://ntfy.sh/)              | Send push notifications to your phone or desktop using PUT/POST                                               |    [![GitHub Stars](https://img.shields.io/github/stars/binwiederhier/ntfy?style=social)](https://github.com/binwiederhier/ntfy)    |                                                                 |    [NS8link](https://github.com/geniusdynamics/ns8-ntfy)    |
| **Tools**     | [Homarr](https://homarr.dev/)         | A simple, yet powerful dashboard for your server.                                                             |         [![GitHub Stars](https://img.shields.io/github/stars/ajnart/homarr?style=social)](https://github.com/ajnart/homarr)         |                                                                 |   [NS8link](https://github.com/geniusdynamics/ns8-homarr)   |
| **Tools** | [Xibo](https://xibosignage.com/) | Digital signage platform to schedule and publish content to screens from a web CMS | [![GitHub Stars](https://img.shields.io/github/stars/xibosignage/xibo-cms?style=social)](https://github.com/xibosignage/xibo-cms) | [ScreenCloud](https://screencloud.com/), [Yodeck](https://www.yodeck.com/) | [NS8link](https://github.com/geniusdynamics/ns8-xibosignage/) |
| **Tools** | [Dashy](https://dashy.to/) | Start page that gathers links and status checks for your services in one dashboard | [![GitHub Stars](https://img.shields.io/github/stars/Lissy93/dashy?style=social)](https://github.com/Lissy93/dashy) | [Heimdall](https://heimdall.site/) | [NS8link](https://github.com/geniusdynamics/ns8-dashy/) |
| **Tools**     | [Warpgate](https://warpgate.null.page/) | Smart SSH, HTTPS and MySQL bastion that requires no client-side software, with a web admin interface | [![GitHub Stars](https://img.shields.io/github/stars/warp-tech/warpgate?style=social)](https://github.com/warp-tech/warpgate) | [Teleport](https://goteleport.com/), [Apache Guacamole](https://guacamole.apache.org/) | [NS8link](https://github.com/geniusdynamics/ns8-warpgate/) |
| **Tools** | [OpenObserve](https://openobserve.ai/) | Observability platform for logs, metrics and traces | [![GitHub Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social)](https://github.com/openobserve/openobserve) | [Datadog](https://www.datadoghq.com/), [Elasticsearch](https://www.elastic.co/) | [NS8link](https://github.com/geniusdynamics/ns8-openobserve/) |
| **monitoring** | [Graylog](https://graylog.org/) | Centralized logging: collect, index and search logs from your whole infrastructure, with dashboards and streams | [![GitHub Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social)](https://github.com/Graylog2/graylog2-server) | [Elasticsearch](https://www.elastic.co/), [Splunk](https://www.splunk.com/) | [NS8link](https://github.com/geniusdynamics/ns8-graylog/) |
| **Tools** | [GitHub Runner](https://github.com/geniusdynamics/ns8-github-runner) | Ephemeral, rootless GitHub Actions runner for NS8 with isolated instances, JIT registration, an optional Podman socket and persistent caches | [![GitHub Stars](https://img.shields.io/github/stars/actions/runner?style=social)](https://github.com/actions/runner) | | [NS8link](https://github.com/geniusdynamics/ns8-github-runner/) |
| **Tools** | [CMDB Sync](https://github.com/geniusdynamics/ns8-cmdb-sync) | Synchronizes assets from NS8 sources into a central CMDB such as GLPI, keeping them in step with DomainMOD and NetBox | [![GitHub Stars](https://img.shields.io/github/stars/glpi-project/glpi?style=social)](https://github.com/glpi-project/glpi) | | [NS8link](https://github.com/geniusdynamics/ns8-cmdb-sync/) |
| **Tools**     | [LinkStack](https://linkstack.org/) | Link page to publish all your links, social profiles and contacts in one place | [![GitHub Stars](https://img.shields.io/github/stars/LinkStackOrg/LinkStack?style=social)](https://github.com/LinkStackOrg/LinkStack) | [Linktree](https://linktr.ee/) | [NS8link](https://github.com/geniusdynamics/ns8-linkstack/) |
| **Tools** | [Kutt](https://kutt.to/) | URL shortener with custom domains, statistics, password protection and an API | [![GitHub Stars](https://img.shields.io/github/stars/thedevs-network/kutt?style=social)](https://github.com/thedevs-network/kutt) | [Bitly](https://bitly.com/), [TinyURL](https://tinyurl.com/) | [NS8link](https://github.com/geniusdynamics/ns8-kutt/) |
| **Tools** | [Shelf](https://www.shelf.nu/) | Asset and equipment tracking with custody, bookings and check-out | [![GitHub Stars](https://img.shields.io/github/stars/Shelf-nu/shelf.nu?style=social)](https://github.com/Shelf-nu/shelf.nu) | [Asset Panda](https://www.assetpanda.com/) | [NS8link](https://github.com/geniusdynamics/ns8-shelf/) |
| **system_administration** | [NetBox](https://netboxlabs.com/) | Network source of truth with IP address management, racks, devices and circuits. | [![GitHub Stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social)](https://github.com/netbox-community/netbox) | | [NS8link](https://github.com/geniusdynamics/ns8-netbox/) |
| **Domain Management** | [DomainMOD](https://domainmod.org/) | Manage domains and internet assets in one place: expiry tracking and renewal calendar, SSL certificates, hosting accounts, watch lists and TLD pricing | [![GitHub Stars](https://img.shields.io/github/stars/domainmod/domainmod?style=social)](https://github.com/domainmod/domainmod) | [WHMCS](https://www.whmcs.com/) | [NS8link](https://github.com/geniusdynamics/ns8-domainmod/) |
| **Web CMS** | [TYPO3](https://typo3.org/) | Enterprise content management system with multiple sites, an optional Valkey page cache, AI and secret integration, and agent access via MCP | [![GitHub Stars](https://img.shields.io/github/stars/TYPO3/typo3?style=social)](https://github.com/TYPO3/typo3) | [Drupal](https://www.drupal.org/), [Joomla](https://www.joomla.org/), [WordPress](https://wordpress.org/) | [NS8link](https://github.com/geniusdynamics/ns8-typo3/) |

[//]: # "Starter Kit For Table"
[//]: # "## 18) Web Analytics "
[//]: #
[//]: # "| Category                 | Company                                      | Description                                                                                     |                                                                     GitHub Stars                                                                      |                                                                            Alternative to                                                                            |                            NS8link                             |"
[//]: # "|:-------------------------|:---------------------------------------------|:------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------:|"

## Upstream version checks

The website compares the container tags in the selected NS8 release's
`org.nethserver.images` label with public Docker Hub and GHCR tags. The card shows
its primary application; app details show registry links, packaged and newest
matching tags, the check time, and supporting containers. GitHub's latest stable
project release is shown separately when a README upstream repository is available.
Updates are subject to review and testing.

These checks add optional `upstream_check` data to `catalog.json` and never change
`repodata.json`, installation commands or image pins. They refresh with the
existing publishing schedule. Older or missing catalogs continue to work, and
checks for a different NS8 module release are ignored by the page.

`upstream.json` maps ambiguous app names to a primary image using its full registry
and repository, without a tag. Otherwise a unique repository basename matching
the module ID is used. Custom-built images may use module version numbers rather
than application versions: for these, set `github` and an explicit `versions`
mapping from **released NS8 module tag** to **packaged upstream application version**.
A new module release requires its own mapping; no old mapping is carried forward.
For example, SuiteCRM module `1.0.0` packages application `8.10.2`.

Comparison is conservative: numeric versions are ordered numerically, prereleases
and moving tags are not compared, and image prefixes/variants must match exactly. NetBox’s documented composite
application/container version suffix is compared numerically.

Updates are split by major version. A newer tag with the same major version
(for example Postgres `15.20` → `15.21`) is an **update**. A newer major version
(Postgres `15` → `18`) is reported separately as a **major upgrade**, because it can
change data formats or configuration and needs a migration plan. Each image shows
both its newest matching tag and, when there is one, its next major version. The
app's own status comes from its primary image only; databases, caches and other
supporting containers are counted apart as dependency updates and major dependency
upgrades. The website can filter by updates, major upgrades or dependency updates.
Pinned digests are displayed, but digest-only rebuilds are not checked. Unknown
version schemes, unsupported/private registries, missing tags, rate limits and
incomplete scans appear as unverified, rather than current. A newer matching tag
found during a partial scan can still flag an update; it is labelled as the newest
found rather than guaranteed latest. Registry queries are deduplicated, have timeouts,
and run only during the build.

Tags are read from each registry's `tags/list` API, which returns every tag (up to
10,000 per page on Docker Hub and 1,000 on GHCR, up to 20 pages), so the packaged tag is found when it exists. Listing
tags is not an image pull and does not count against Docker Hub pull limits.
Docker Hub requests use the organisation secrets `DOCKER_HUB_USERNAME` and
`DOCKER_HUB_ACCESS_TOKEN` when they are set, and run anonymously otherwise. The
credentials are only sent to Docker's token service, never to the registry or into
`catalog.json`. `lscr.io` images are read from the same LinuxServer images on GHCR.

Run without external upstream calls with `python3 buildsite.py --skip-upstream`.
`--org-repos` also disables all upstream network checks for offline builds. Run
comparison and failure-handling tests with `python3 -m unittest discover -s .tests`.
The optional browser regression check is `node .tests/test_site.cjs` (requires
Playwright and Chromium; set `CHROMIUM_PATH` if Chromium is installed elsewhere).
