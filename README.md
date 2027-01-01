<div align="center">

# Mohammed Yousuf Ansari

**Software Developer** · Frontend & Full-Stack · Open-Source Contributor · Pune, India

[![Portfolio](https://img.shields.io/badge/Portfolio-yousufffff.github.io-111827?style=flat-square&logo=googlechrome&logoColor=white)](https://yousufffff.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammed-yousuf-ansari-935388342/)
[![Email](https://img.shields.io/badge/Email-ansariyousuf513%40gmail.com-111827?style=flat-square&logo=gmail&logoColor=white)](mailto:ansariyousuf513@gmail.com)
![Status](https://img.shields.io/badge/Open_to-Software_Developer_roles-16a34a?style=flat-square)

</div>

---

Software developer with **229 merged pull requests** in production open-source codebases — Apache Superset, Kubernetes SIGs, RISC-V International and the Mifos Initiative. I recently **completed the Mifos Summer of Code (MSOC) 2026 internship**, where I shipped the loan product creation experience for a fintech platform used by microfinance institutions in 40+ countries.

I work mainly in **TypeScript and Angular** on the frontend, with backend work in **Java / Spring Boot** and a data background from production analytics.

## Highlights

<!-- AUTO:SUMMARY:START -->
| Highlight | Details |
|:--|:--|
| **Software Intern, Mifos Initiative** | MSOC 2026, completed · delivered the UI Product Templates project for a fintech platform used in 40+ countries, including **13 loan product templates** · [PRs](#mifos-x-web-app) |
| **229 merged pull requests** | Across six open-source organizations · [view all](https://github.com/search?q=author%3AYousufFFFF+type%3Apr+is%3Amerged&type=pullrequests) |
| **Mifos X Tenant Management Plugin** | Java / Spring Boot plugin for Apache Fineract — security, tenant provisioning and lifecycle · [PRs](#mifos-x-tenant-management-plugin) |
| **Apache Superset** · 76K ★ | Fixes in the ECharts & deck.gl rendering internals, shipped in `v6.0` · [PRs](#apache-superset) |
| **Kubernetes SIGs** · Headlamp 8K ★ | Merged into the CNCF web UI for managing Kubernetes clusters · [PRs](#headlamp-kubernetes-sigs) |
| **RISC-V International** | Merged into the official machine-readable ISA specification database · [PRs](#risc-v-unified-database) |
| **Fineract** | 3 merged PRs · [PRs](#fineract) |
| **Anodos** | 19 merged PRs · [PRs](#anodos) |
| **Mcp Mifosx** | 60 merged PRs · [PRs](#mcp-mifosx) |
| **Mifos X Web App React** | 15 merged PRs · [PRs](#mifos-x-web-app-react) |
| **Mobile Banking** | 7 merged PRs · [PRs](#mobile-banking) |
| **Online Banking** | 7 merged PRs · [PRs](#online-banking) |
| **Savings Plugin** | 2 merged PRs · [PRs](#savings-plugin) |
| **Zowe Explorer Vscode** | 1 merged PR · [PRs](#zowe-explorer-vscode) |
<!-- AUTO:SUMMARY:END -->

## Experience

**Software Intern — Mifos Initiative** (Mifos Summer of Code 2026)<br/>
<sub>May – Aug 2026 · Completed · Angular, TypeScript, Java, Apache Fineract</sub>

- Built the loan product creation flow for the Mifos X web app: a landing page and a 7-step Angular Material stepper with a human-readable review step
- Designed hidden-defaults payload logic so products submit valid API payloads without exposing every field to the user
- Delivered a library of **13 loan product templates** — BNPL, gold, auto, JLG, home, mortgage, consumer durable and more
- Added white-label tenant theming end to end: web UI plus the Fineract backend endpoints behind it
- **94 merged PRs** across the Mifos web app and Fineract plugins; still contributing after the internship (tenant management UI and plugin)

**Open-Source Contributor — Apache Superset**<br/>
<sub>Nov 2025 – present · TypeScript, React, ECharts, deck.gl</sub>

- Fixes in the ECharts and deck.gl plugin internals of a 75K-star BI platform, shipped in `v6.0`
- Resolved a WebGL freeze in the deck.gl contour layer and duplicate / colliding legends in timeseries charts

**Data Analyst — Inspacco**<br/>
<sub>6 months · SQL, Python, dashboards</sub>

- Built operational dashboards for facility-management clients and standardized schemas across inconsistent data sources

## Tech Stack

| Area | Technologies |
|:--|:--|
| **Languages** | TypeScript, JavaScript, Python, Java, SQL, C++ |
| **Frontend** | Angular, Angular Material, React, ECharts, deck.gl |
| **Backend** | Spring Boot, Node.js, Django, REST APIs |
| **Data & Tools** | PostgreSQL, Redis, Docker, Git, Pandas, scikit-learn, Apache Superset |

## Open-Source Contributions

<!-- AUTO:TABLES:START -->
### Mifos X Web App

| PR | What it did | Merged |
|:--|:--|:--|
| [#5000](https://github.com/openMF/web-app/pull/5000) | **WEB-1740** — Redesign the head cashier supply with vault piece counts and register status | Dec 2026 |
| [#4609](https://github.com/openMF/web-app/pull/4609) | **WEB-1739** — Redesign the vault opening with a second custodian signing from their own session | Dec 2026 |
| [#4908](https://github.com/openMF/web-app/pull/4908) | **WEB-2058** — Translate the calculation type of a breach | Dec 2026 |
| [selfservice-plugin #443](https://github.com/openMF/selfservice-plugin/pull/443) | **MX-896** — Require a video for changes to the plugin | Dec 2026 |
| [#4848](https://github.com/openMF/web-app/pull/4848) | **WEB-1869** — Fix the breach and near breach lists and limit their names | Dec 2026 |
| [selfservice-plugin #433](https://github.com/openMF/selfservice-plugin/pull/433) | **MX-844** — Fix the review comments of the shareholder verification | Dec 2026 |
| [#4789](https://github.com/openMF/web-app/pull/4789) | **WEB-1926** — Play video documents (MP4, WebM, MOV) in the document previews | Dec 2026 |

<details>
<summary>Show 87 more Mifos PRs</summary>
<br/>

| PR | What it did | Merged |
|:--|:--|:--|
| [selfservice-plugin #432](https://github.com/openMF/selfservice-plugin/pull/432) | **MX-844** — Verify the shareholders with 25 % or more of a company | Dec 2026 |
| [selfservice-plugin #428](https://github.com/openMF/selfservice-plugin/pull/428) | **MX-842** — Find an existing client by any ID on file | Dec 2026 |
| [selfservice-plugin #423](https://github.com/openMF/selfservice-plugin/pull/423) | **MX-838** — Refuse a recovery code by SMS when no channel is available | Dec 2026 |
| [selfservice-plugin #416](https://github.com/openMF/selfservice-plugin/pull/416) | **MX-828** — Accept the username when renewing a password | Dec 2026 |
| [selfservice-plugin #415](https://github.com/openMF/selfservice-plugin/pull/415) | **MX-829** — Show transaction PIN events in the activity history | Dec 2026 |
| [selfservice-plugin #414](https://github.com/openMF/selfservice-plugin/pull/414) | **MX-835** — Do not count completed authenticator challenges in the rate limit | Dec 2026 |
| [selfservice-plugin #412](https://github.com/openMF/selfservice-plugin/pull/412) | **MX-834** — Handle simultaneous chat and contact requests | Dec 2026 |
| [selfservice-plugin #411](https://github.com/openMF/selfservice-plugin/pull/411) | **MX-833** — Fix the PIN change after a wrong PIN | Dec 2026 |
| [selfservice-plugin #408](https://github.com/openMF/selfservice-plugin/pull/408) | **MX-827** — Record when staff inactivate a self-service user | Dec 2026 |
| [selfservice-plugin #402](https://github.com/openMF/selfservice-plugin/pull/402) | **MX-814** — Add a public list of company types for entity self-enrollment | Dec 2026 |
| [selfservice-plugin #401](https://github.com/openMF/selfservice-plugin/pull/401) | **MX-813** — Fix the existing-client lookup on standard Fineract | Dec 2026 |
| [selfservice-plugin #387](https://github.com/openMF/selfservice-plugin/pull/387) | **MX-810** — Make officeName optional for same-bank beneficiaries | Dec 2026 |
| [selfservice-plugin #384](https://github.com/openMF/selfservice-plugin/pull/384) | **MX-808** — Staff control, purge, REST tests and threat model for the transaction PIN | Dec 2026 |
| [selfservice-plugin #383](https://github.com/openMF/selfservice-plugin/pull/383) | **MX-806** — Ask for the additional factor from a daily total of PIN-authorized amounts | Dec 2026 |
| [selfservice-plugin #382](https://github.com/openMF/selfservice-plugin/pull/382) | **MX-807** — Ask for the account password before the transaction PIN is set up or changed | Dec 2026 |
| [selfservice-plugin #373](https://github.com/openMF/selfservice-plugin/pull/373) | **MX-804** — Require the transaction PIN to send a remittance | Dec 2026 |
| [selfservice-plugin #372](https://github.com/openMF/selfservice-plugin/pull/372) | **MX-803** — Require the transaction PIN to add, change or remove a beneficiary | Dec 2026 |
| [selfservice-plugin #371](https://github.com/openMF/selfservice-plugin/pull/371) | **MX-805** — Add challenge status endpoint and display details to transaction authorization challenges | Dec 2026 |
| [selfservice-plugin #370](https://github.com/openMF/selfservice-plugin/pull/370) | **MX-802** — Rework the transaction PIN as a separate authorization framework | Dec 2026 |
| [selfservice-plugin #369](https://github.com/openMF/selfservice-plugin/pull/369) | **MX-802** — Transaction PIN and step-up authorization | Dec 2026 |
| [#4539](https://github.com/openMF/web-app/pull/4539) | **WEB-1682** — Show the receivable and goodwill credit accounts on the working capital product view, and keep the product type in the list URL | Dec 2026 |
| [selfservice-plugin #314](https://github.com/openMF/selfservice-plugin/pull/314) | **MX-746** — Add self-service API to upload and list KYC documents | Dec 2026 |
| [selfservice-plugin #298](https://github.com/openMF/selfservice-plugin/pull/298) | **MX-712** — Add nearest-branch locator endpoint | Dec 2026 |
| [#4295](https://github.com/openMF/web-app/pull/4295) | **WEB-1446** — Redesign backend info footer as a status bar with a System information panel | Nov 2026 |
| [#4163](https://github.com/openMF/web-app/pull/4163) | **WEB-1307** — Enable the Data Table edit button for stored old dates, zeros and No values | Oct 2026 |
| [#4093](https://github.com/openMF/web-app/pull/4093) | **WEB-1297** — Show distinct login failed and session expired messages | Oct 2026 |
| [#4047](https://github.com/openMF/web-app/pull/4047) | **WEB-1269** — Fix remaining translation defects missed by WEB-1266 | Sep 2026 |
| [#4041](https://github.com/openMF/web-app/pull/4041) | **WEB-1266** — Fix translation defects across all 13 locale catalogues | Sep 2026 |
| [#4036](https://github.com/openMF/web-app/pull/4036) | **WEB-1252** — Add tenant creation, editing and lifecycle actions | Sep 2026 |
| [#4035](https://github.com/openMF/web-app/pull/4035) | **WEB-1242** — Add the tenant management administration UI | Sep 2026 |
| [#4025](https://github.com/openMF/web-app/pull/4025) | **WEB-1248** — Keep typed decimals in the loan application principal | Sep 2026 |
| [#4012](https://github.com/openMF/web-app/pull/4012) | **WEB-1246** — Keep the operator on their step and show per-step status in the guided wizard | Sep 2026 |
| [#4011](https://github.com/openMF/web-app/pull/4011) | **WEB-1245** — Allow decimal nominal interest rate when creating a loan account | Sep 2026 |
| [#3998](https://github.com/openMF/web-app/pull/3998) | **WEB-1241** — Add guarantors as a tab under the loan account box | Sep 2026 |
| [#3994](https://github.com/openMF/web-app/pull/3994) | **WEB-1239** — Render the Eclipse BIRT report preview | Sep 2026 |
| [#3992](https://github.com/openMF/web-app/pull/3992) | **WEB-1237** — Restore guarantor management on loan accounts | Sep 2026 |
| [#3984](https://github.com/openMF/web-app/pull/3984) | **WEB-1226** — Download any document, and preview xlsx and csv files | Sep 2026 |
| [#3982](https://github.com/openMF/web-app/pull/3982) | **WEB-1231** — Name the guided interest rate and grace fields for what they measure | Sep 2026 |
| [#3976](https://github.com/openMF/web-app/pull/3976) | **WEB-1222** — Fix PDF document preview rendering blank | Sep 2026 |
| [#3969](https://github.com/openMF/web-app/pull/3969) | **WEB-1220** — Show charges, allocations and cycle variations on the guided review | Sep 2026 |
| [#3966](https://github.com/openMF/web-app/pull/3966) | **WEB-1217** — Stop the newest word re-animating when a token changes nothing on screen | Sep 2026 |
| [#3963](https://github.com/openMF/web-app/pull/3963) | **WEB-1216** — Steady the follow-up chips, show turn progress, stop the rail covering the conversation | Sep 2026 |
| [#3960](https://github.com/openMF/web-app/pull/3960) | **WEB-1215** — Translate the guided loan product wizard chrome | Sep 2026 |
| [#3959](https://github.com/openMF/web-app/pull/3959) | **WEB-1214** — Improve Copilot launcher, thinking/streaming states and output export | Sep 2026 |
| [#3951](https://github.com/openMF/web-app/pull/3951) | **WEB-1212** — Hide the duplicate Previous/Next row on the Accounting step | Sep 2026 |
| [#3946](https://github.com/openMF/web-app/pull/3946) | **WEB-1209** — Explain why the guided loan product wizard cannot submit | Sep 2026 |
| [#3944](https://github.com/openMF/web-app/pull/3944) | **WEB-1201** — Improve Copilot reasoning and response UX | Sep 2026 |
| [#3937](https://github.com/openMF/web-app/pull/3937) | **WEB-1199** — Validate numeric input in the guided loan product wizard | Sep 2026 |
| [#3936](https://github.com/openMF/web-app/pull/3936) | **WEB-1198** — Source delinquency bucket options from the tenant template | Aug 2026 |
| [#3934](https://github.com/openMF/web-app/pull/3934) | **WEB-1196** — Source loan product template currency options from the tenant template | Aug 2026 |
| [#3930](https://github.com/openMF/web-app/pull/3930) | **WEB-1190** — Host Classic step components in the Custom/Advanced loan product wizard | Aug 2026 |
| [#3925](https://github.com/openMF/web-app/pull/3925) | **WEB-1189** — Repair search spec selectors for IME regression test | Aug 2026 |
| [#3890](https://github.com/openMF/web-app/pull/3890) | **WEB-1167** — Correct installment multiple default and localize product card descriptions | Aug 2026 |
| [#3884](https://github.com/openMF/web-app/pull/3884) | **WEB-1162** — Implement Loan vs Securities / FD product template | Aug 2026 |
| [#3878](https://github.com/openMF/web-app/pull/3878) | **WEB-1159** — Implement Credit Card EMI loan product template | Aug 2026 |
| [#3874](https://github.com/openMF/web-app/pull/3874) | **Consumer Durable template** — latest addition to the loan product library | Aug 2026 |
| [#3866](https://github.com/openMF/web-app/pull/3866) | **JLG template** — Joint Liability Group lending, core to group microfinance | Aug 2026 |
| [#3863](https://github.com/openMF/web-app/pull/3863) | **Auto loan template** — vehicle financing product | Aug 2026 |
| [#3856](https://github.com/openMF/web-app/pull/3856) | **Gold loan template** — collateral-backed lending product | Aug 2026 |
| [#3855](https://github.com/openMF/web-app/pull/3855) | **WEB-1143** — Call /branding only when production mode is enabled | Aug 2026 |
| [#3840](https://github.com/openMF/web-app/pull/3840) | **Home & mortgage products** — long-tenure secured lending templates | Aug 2026 |
| [#3838](https://github.com/openMF/web-app/pull/3838) | **Theme translation & brand colours** — localized theme page with custom hex support | Aug 2026 |
| [selfservice-plugin #188](https://github.com/openMF/selfservice-plugin/pull/188) | **Backend — tenant theming API** — Fineract plugin endpoints for branding & custom colours | Aug 2026 |
| [#3831](https://github.com/openMF/web-app/pull/3831) | **WEB-1120** — Show translated Deferred income tab label | Aug 2026 |
| [#3830](https://github.com/openMF/web-app/pull/3830) | **BNPL product template** — implemented the Buy Now Pay Later loan product | Aug 2026 |
| [#3817](https://github.com/openMF/web-app/pull/3817) | **WEB-1113** — Improve theme consistency for loan product creation wizard | Aug 2026 |
| [#3804](https://github.com/openMF/web-app/pull/3804) | **WEB-1108** — Read tenant branding without credentials | Aug 2026 |
| [#3784](https://github.com/openMF/web-app/pull/3784) | **Theme management** — tenant-level theming page for white-labelled deployments | Aug 2026 |
| [selfservice-plugin #184](https://github.com/openMF/selfservice-plugin/pull/184) | **Backend — tenant branding API** — Fineract plugin endpoint serving branding to client apps | Aug 2026 |
| [#3781](https://github.com/openMF/web-app/pull/3781) | **WEB-1006** — Feat: move backend info to System Information | Aug 2026 |
| [#3780](https://github.com/openMF/web-app/pull/3780) | **WEB-1083** — Docs: document MIFOS_PRODUCTION_MODE behavior | Jul 2026 |
| [#3764](https://github.com/openMF/web-app/pull/3764) | **New loan products** — Two Wheeler, Education and Agricultural templates | Jul 2026 |
| [#3711](https://github.com/openMF/web-app/pull/3711) | **WEB-1031** — Improve loan product creation UI and localization | Jul 2026 |
| [#3701](https://github.com/openMF/web-app/pull/3701) | **Product Templates launch** — landing page with personal & advance loan flows | Jul 2026 |
| [#3535](https://github.com/openMF/web-app/pull/3535) | **WEB-918** — Fix savings application edit flow | Apr 2026 |
| [#3466](https://github.com/openMF/web-app/pull/3466) | **WEB-134** — Fix floating rates creation bugs | Apr 2026 |
| [#3451](https://github.com/openMF/web-app/pull/3451) | **WEB-100** — Update account state messages to 'Found' across all languages | Mar 2026 |
| [#3389](https://github.com/openMF/web-app/pull/3389) | **WEB-865** — Add translations for permission names using ngx-translate | Mar 2026 |
| [#3385](https://github.com/openMF/web-app/pull/3385) | **WEB-859** — Follow-up update after review feedback | Mar 2026 |
| [#3381](https://github.com/openMF/web-app/pull/3381) | **WEB-859** — Update Role Permission Search Field | Mar 2026 |
| [#3380](https://github.com/openMF/web-app/pull/3380) | **WEB-38** — Fix guarantors page data display and update breadcrumb to Loans | Mar 2026 |
| [#3379](https://github.com/openMF/web-app/pull/3379) | **WEB-849** — Replace reschedule date picker with installment dropdown and fix spacing | Mar 2026 |
| [#3276](https://github.com/openMF/web-app/pull/3276) | **WEB-222** — Family Members in Create Client stepper preview page not rendered correctly. | Mar 2026 |
| [#3263](https://github.com/openMF/web-app/pull/3263) | **WEB-804** — Support compact numeric date input parsing | Mar 2026 |
| [#3238](https://github.com/openMF/web-app/pull/3238) | **WEB-802** — Document password configuration variables in README | Feb 2026 |
| [#3237](https://github.com/openMF/web-app/pull/3237) | **WEB-801** — Upgrade minor versions of WebApp dependencies | Feb 2026 |
| [#3234](https://github.com/openMF/web-app/pull/3234) | **WEB-628** — Standardize password minimum length validation and error handling | Feb 2026 |

</details>

### Mifos X Tenant Management Plugin

| PR | What it did | Merged |
|:--|:--|:--|
| [#7](https://github.com/openMF/mifos-x-tenantmanagement-plugin/pull/7) | **MX-421** — Classify database connection failures and probe the server | Sep 2026 |
| [#6](https://github.com/openMF/mifos-x-tenantmanagement-plugin/pull/6) | **MX-419** — Document the tenant management plugin | Sep 2026 |
| [#5](https://github.com/openMF/mifos-x-tenantmanagement-plugin/pull/5) | **MX-418** — Add tenant update, status changes and removal | Sep 2026 |
| [#4](https://github.com/openMF/mifos-x-tenantmanagement-plugin/pull/4) | **MX-417** — Add tenant creation, provisioning and the administration audit trail | Sep 2026 |
| [#3](https://github.com/openMF/mifos-x-tenantmanagement-plugin/pull/3) | **MX-416** — Add super master security and the read-only tenant registry API | Sep 2026 |
| [#2](https://github.com/openMF/mifos-x-tenantmanagement-plugin/pull/2) | **MX-415** — Upgrade to Java 25 and Spring Boot 4.1 | Sep 2026 |
| [#1](https://github.com/openMF/mifos-x-tenantmanagement-plugin/pull/1) | **MX-410** — Add Maven build, CI and contributor docs | Sep 2026 |

### Apache Superset

| PR | What it did | Merged |
|:--|:--|:--|
| [#36214](https://github.com/apache/superset/pull/36214) | Timeseries: correct x-axis ordering for string and numeric-like dimensions | Dec 2026 |
| [#38126](https://github.com/apache/superset/pull/38126) | **Time shift handling** — corrected time-shift logic in Timeseries transformProps | Jul 2026 |
| [#37244](https://github.com/apache/superset/pull/37244) | **WebGL freeze fix** — clamped & auto-scaled `cellSize` in deck.gl contour to prevent GPU hangs | Jan 2026 |
| [#37217](https://github.com/apache/superset/pull/37217) | **Legend dedup** — killed duplicate legend entries in mixed timeseries charts | Jan 2026 |
| [#36306](https://github.com/apache/superset/pull/36306) | **Scroll legend** — stopped label collisions in horizontal ECharts layouts | Dec 2025 |
| [#36264](https://github.com/apache/superset/pull/36264) | **Docs** — clarified duplicate report delivery for Alerts & Reports | Nov 2025 |

### Headlamp (Kubernetes SIGs)

[Headlamp](https://github.com/kubernetes-sigs/headlamp) is the CNCF / Kubernetes SIGs web UI for managing clusters — fully-featured, user-friendly and extensible.

| PR | What it did | Merged |
|:--|:--|:--|
| [#7304](https://github.com/kubernetes-sigs/headlamp/pull/7304) | Frontend: CronJob: Spawn Job on the CronJob's cluster | Oct 2026 |
| [#7626](https://github.com/kubernetes-sigs/headlamp/pull/7626) | Frontend: ingress: Fix pathType lookup on rules without http | Oct 2026 |
| [#7363](https://github.com/kubernetes-sigs/headlamp/pull/7363) | Frontend: plugins: Only fetch the active locale for plugin i18n | Aug 2026 |
| [#6844](https://github.com/kubernetes-sigs/headlamp/pull/6844) | **Node shell error surfacing** — made pod creation failures visible in NodeShellTerminal instead of failing silently | Aug 2026 |

### RISC-V Unified Database

The official machine-readable database of the RISC-V ISA specification, maintained by RISC-V International — it generates the ISA manuals, compliance tests and tooling used across the ecosystem.

| PR | What it did | Merged |
|:--|:--|:--|
| [#2600](https://github.com/riscv/riscv-unified-db/pull/2600) | Csr: forward menvcfgh accesses to the parent menvcfg CSR | Nov 2026 |
| [#2578](https://github.com/riscv/riscv-unified-db/pull/2578) | Data: correct Sv32 page table level count from 3 to 2 | Sep 2026 |
| [#2577](https://github.com/riscv/riscv-unified-db/pull/2577) | Data: make Zbc require Zbkc and define clmul/clmulh in Zbkc | Sep 2026 |
| [#2264](https://github.com/riscv/riscv-unified-db/pull/2264) | **Floating-point CSR pseudoinstructions** — added `fscsr`, `fsrm` and `fsflags` to the `csrrw` instruction definition | Jul 2026 |

### Fineract

| PR | What it did | Merged |
|:--|:--|:--|
| [#7576](https://github.com/apache/fineract/pull/7576) | **FINERACT-3660** — Improve OAuth2 login and session handling | Dec 2026 |
| [#7520](https://github.com/apache/fineract/pull/7520) | **FINERACT-3640** — Fix formatting in MimeContentPolicy | Dec 2026 |
| [#7518](https://github.com/apache/fineract/pull/7518) | **FINERACT-3640** — Accept video and JSON document uploads | Dec 2026 |

### Anodos

| PR | What it did | Merged |
|:--|:--|:--|
| [#19](https://github.com/muzz1297/Anodos/pull/19) | Update Expo and React Native | Dec 2026 |
| [#18](https://github.com/muzz1297/Anodos/pull/18) | Add a guide for the Play Store | Dec 2026 |
| [#17](https://github.com/muzz1297/Anodos/pull/17) | Show the ANODOS logo as app icon and start screen | Dec 2026 |
| [#16](https://github.com/muzz1297/Anodos/pull/16) | Count push-ups and pull-ups with the camera | Dec 2026 |
| [#15](https://github.com/muzz1297/Anodos/pull/15) | Prepare the backend to go online | Dec 2026 |
| [#14](https://github.com/muzz1297/Anodos/pull/14) | Test and build the app automatically on GitHub | Dec 2026 |
| [#13](https://github.com/muzz1297/Anodos/pull/13) | Remove, block and report people | Dec 2026 |
| [#12](https://github.com/muzz1297/Anodos/pull/12) | Privacy policy, and Help & Support | Dec 2026 |
| [#11](https://github.com/muzz1297/Anodos/pull/11) | Delete an account in the app or on a web page | Dec 2026 |
| [#10](https://github.com/muzz1297/Anodos/pull/10) | Subscribe to Compete through Google Play | Dec 2026 |
| [#9](https://github.com/muzz1297/Anodos/pull/9) | Stay logged in while using the app, and a phone checklist | Dec 2026 |
| [#8](https://github.com/muzz1297/Anodos/pull/8) | Push notifications for friend requests and challenges | Dec 2026 |
| [#7](https://github.com/muzz1297/Anodos/pull/7) | Activity feed: friends' workouts and beaten records | Dec 2026 |
| [#6](https://github.com/muzz1297/Anodos/pull/6) | Challenges between friends | Dec 2026 |
| [#5](https://github.com/muzz1297/Anodos/pull/5) | Streaks built around each user's rest days | Dec 2026 |
| [#4](https://github.com/muzz1297/Anodos/pull/4) | Reset a forgotten password with an emailed code | Dec 2026 |
| [#3](https://github.com/muzz1297/Anodos/pull/3) | Compete: consistency battles and leaderboard | Dec 2026 |
| [#2](https://github.com/muzz1297/Anodos/pull/2) | Compete: 30-day free trial | Dec 2026 |
| [#1](https://github.com/muzz1297/Anodos/pull/1) | Fix data loss, session, security and sync bugs in the app and backend | Dec 2026 |

### Mcp Mifosx

| PR | What it did | Merged |
|:--|:--|:--|
| [#797](https://github.com/openMF/mcp-mifosx/pull/797) | Temporal: the vision model's own civilRegistryVerified answer stands | Dec 2026 |
| [#783](https://github.com/openMF/mcp-mifosx/pull/783) | Sandbox: one registration run writes to Fineract at a time | Dec 2026 |
| [#775](https://github.com/openMF/mcp-mifosx/pull/775) | Sandbox: eligibility's move carries what its rules read | Dec 2026 |
| [#774](https://github.com/openMF/mcp-mifosx/pull/774) | Sandbox: intake records and sets aside a lead in one LOS transaction | Dec 2026 |
| [#766](https://github.com/openMF/mcp-mifosx/pull/766) | Sandbox: registration claims the opportunity before it writes to Fineract | Dec 2026 |
| [#763](https://github.com/openMF/mcp-mifosx/pull/763) | Sandbox: race tests for the commercial flow, on both engines | Dec 2026 |
| [#760](https://github.com/openMF/mcp-mifosx/pull/760) | Sandbox: update Fineract to the develop build of 2026-11-30 | Dec 2026 |
| [#750](https://github.com/openMF/mcp-mifosx/pull/750) | Sandbox: check the client's name and the loan before registration writes to Fineract | Dec 2026 |
| [#748](https://github.com/openMF/mcp-mifosx/pull/748) | Sandbox: run the demo on Conductor, and compare the two engines | Nov 2026 |
| [#736](https://github.com/openMF/mcp-mifosx/pull/736) | Sandbox: run identity and assessment on Conductor | Nov 2026 |
| [#735](https://github.com/openMF/mcp-mifosx/pull/735) | Sandbox: run eligibility and registration on Conductor | Nov 2026 |
| [#734](https://github.com/openMF/mcp-mifosx/pull/734) | Sandbox: finish an interrupted intake on a resend, on both engines | Nov 2026 |
| [#712](https://github.com/openMF/mcp-mifosx/pull/712) | Sandbox: add Conductor OSS and run the intake workflow on it | Nov 2026 |
| [#703](https://github.com/openMF/mcp-mifosx/pull/703) | Sandbox: refuse a stale consent_missing, retry a check only when it is one | Nov 2026 |
| [#702](https://github.com/openMF/mcp-mifosx/pull/702) | Sandbox: send a phone another Fineract client has to a person | Nov 2026 |
| [#701](https://github.com/openMF/mcp-mifosx/pull/701) | Sandbox: run the commercial flow end to end in one demo script | Nov 2026 |
| [#699](https://github.com/openMF/mcp-mifosx/pull/699) | Sandbox: attach the checked CURP image to the Fineract client | Nov 2026 |
| [#696](https://github.com/openMF/mcp-mifosx/pull/696) | Sandbox: assess opportunities, rules propose and a person confirms | Nov 2026 |
| [#695](https://github.com/openMF/mcp-mifosx/pull/695) | Sandbox: build the OpenFn adaptors into the worker, no route out | Nov 2026 |
| [#693](https://github.com/openMF/mcp-mifosx/pull/693) | Sandbox: register qualified opportunities in Fineract | Nov 2026 |
| [#692](https://github.com/openMF/mcp-mifosx/pull/692) | Sandbox: give the loan flow's vision step the time a CPU needs | Nov 2026 |
| [#687](https://github.com/openMF/mcp-mifosx/pull/687) | Sandbox: identity document check for the commercial flow | Nov 2026 |
| [#680](https://github.com/openMF/mcp-mifosx/pull/680) | Sandbox: eligibility rules for qualifying opportunities | Nov 2026 |
| [#679](https://github.com/openMF/mcp-mifosx/pull/679) | Sandbox: a token per LOS caller | Nov 2026 |
| [#673](https://github.com/openMF/mcp-mifosx/pull/673) | Sandbox: opportunity intake for the commercial flow | Nov 2026 |
| [#670](https://github.com/openMF/mcp-mifosx/pull/670) | Sandbox: restart the OpenFn worker when it stops claiming runs | Nov 2026 |
| [#669](https://github.com/openMF/mcp-mifosx/pull/669) | Sandbox: replace Fineract's default admin password on first run | Oct 2026 |
| [#667](https://github.com/openMF/mcp-mifosx/pull/667) | Sandbox: require an API key on the Lightning webhook triggers | Oct 2026 |
| [#664](https://github.com/openMF/mcp-mifosx/pull/664) | Sandbox: pin the OpenFn adaptors instead of installing @latest | Oct 2026 |
| [#654](https://github.com/openMF/mcp-mifosx/pull/654) | Sandbox: sign the Fineract write-back in as agent-writeback, not the admin | Oct 2026 |
| [#651](https://github.com/openMF/mcp-mifosx/pull/651) | Sandbox: README with the architecture, how to run and extend, and a threat model | Oct 2026 |
| [#650](https://github.com/openMF/mcp-mifosx/pull/650) | Sandbox: reap the zombie processes Fineract's health check leaves | Oct 2026 |
| [#643](https://github.com/openMF/mcp-mifosx/pull/643) | Sandbox: decision agent in the loan flow, with an evidence gate | Oct 2026 |
| [#641](https://github.com/openMF/mcp-mifosx/pull/641) | Sandbox: harden every service and segment the networks | Oct 2026 |
| [#631](https://github.com/openMF/mcp-mifosx/pull/631) | Sandbox: LOS service for commercial opportunities | Oct 2026 |
| [#627](https://github.com/openMF/mcp-mifosx/pull/627) | Sandbox: Pi agent image with its own MCP server per agent | Oct 2026 |
| [#626](https://github.com/openMF/mcp-mifosx/pull/626) | Python: build the MCP server image on Python 3.15 | Oct 2026 |
| [#624](https://github.com/openMF/mcp-mifosx/pull/624) | Openfn: retry gateway callbacks and fail cases stuck on OpenFn | Oct 2026 |
| [#623](https://github.com/openMF/mcp-mifosx/pull/623) | Sandbox: Fineract service user and role per agent | Oct 2026 |
| [#621](https://github.com/openMF/mcp-mifosx/pull/621) | Sandbox: start tzdata before the Lightning setup script | Oct 2026 |
| [#616](https://github.com/openMF/mcp-mifosx/pull/616) | Mcp: per-agent tool profiles, read-only tools by default | Oct 2026 |
| [#614](https://github.com/openMF/mcp-mifosx/pull/614) | Openfn: install curl in the gateway image for its healthcheck | Oct 2026 |
| [#612](https://github.com/openMF/mcp-mifosx/pull/612) | Sandbox: optional Ollama with text and vision models in the compose stack | Oct 2026 |
| [#578](https://github.com/openMF/mcp-mifosx/pull/578) | Sandbox: agentic gateway and one-shot OpenFn bootstrap in the compose stack | Oct 2026 |
| [#566](https://github.com/openMF/mcp-mifosx/pull/566) | Openfn: send X-OpenFn-Secret on gateway callbacks | Oct 2026 |
| [#564](https://github.com/openMF/mcp-mifosx/pull/564) | Sandbox: OpenFn Lightning, worker and generated secrets in the compose stack | Oct 2026 |
| [#563](https://github.com/openMF/mcp-mifosx/pull/563) | Sandbox: docker compose for Fineract and the Mifos X web app | Oct 2026 |
| [#548](https://github.com/openMF/mcp-mifosx/pull/548) | Openfn: step-by-step README to replicate the full Fineract + Ollama + OpenFn setup | Oct 2026 |
| [#547](https://github.com/openMF/mcp-mifosx/pull/547) | Openfn: CURP vision analysis with Ollama, CURP clave as client externalId and vision note on the loan | Oct 2026 |
| [#546](https://github.com/openMF/mcp-mifosx/pull/546) | Openfn: Ollama underwriting decision with guardrail and decision note on the Fineract loan | Oct 2026 |
| [#545](https://github.com/openMF/mcp-mifosx/pull/545) | Openfn: replace simulated Fineract job with real client, loan and approve write-back | Oct 2026 |
| [#544](https://github.com/openMF/mcp-mifosx/pull/544) | Openfn: add README for deploying OpenFn Lightning and building the gateway | Oct 2026 |
| [#543](https://github.com/openMF/mcp-mifosx/pull/543) | Openfn: add .gitignore for build output and OpenFn CLI deploy artifacts | Oct 2026 |
| [#542](https://github.com/openMF/mcp-mifosx/pull/542) | Openfn: read run id from Lightning x-meta-run-id webhook response header | Oct 2026 |
| [#541](https://github.com/openMF/mcp-mifosx/pull/541) | Openfn: keep assessments in underwriting summary and reject callbacks without workflowId | Oct 2026 |
| [#540](https://github.com/openMF/mcp-mifosx/pull/540) | Openfn: make gateway callback base URL configurable via OPENFN_GATEWAY_BASE_URL | Oct 2026 |
| [#539](https://github.com/openMF/mcp-mifosx/pull/539) | Openfn: use language-http v7 post(url, body, options) signature in callback jobs | Oct 2026 |
| [#538](https://github.com/openMF/mcp-mifosx/pull/538) | Openfn: pin gateway HTTP client to HTTP/1.1 to avoid h2c upgrade failure with Lightning | Oct 2026 |
| [#537](https://github.com/openMF/mcp-mifosx/pull/537) | Openfn: add source_trigger and target_job to webhook edges in project.yaml | Oct 2026 |
| [#523](https://github.com/openMF/mcp-mifosx/pull/523) | Docs: add Agentic Platform Architecture diagram to README | Oct 2026 |

### Mifos X Web App React

| PR | What it did | Merged |
|:--|:--|:--|
| [#425](https://github.com/openMF/mifos-x-web-app-react/pull/425) | **MXWAR-482** — Add the Home Loan and Mortgage Loan (LAP) templates | Dec 2026 |
| [#424](https://github.com/openMF/mifos-x-web-app-react/pull/424) | **MXWAR-363** — Add Breach Configuration for working capital products | Dec 2026 |
| [#422](https://github.com/openMF/mifos-x-web-app-react/pull/422) | **MXWAR-431** — Add Working Capital product create, edit and clone | Dec 2026 |
| [#421](https://github.com/openMF/mifos-x-web-app-react/pull/421) | **MXWAR-469** — Add the Gold Loan and Loan vs Securities templates | Dec 2026 |
| [#409](https://github.com/openMF/mifos-x-web-app-react/pull/409) | **MXWAR-418** — Add Working Capital products to the loan product list and view | Dec 2026 |
| [#408](https://github.com/openMF/mifos-x-web-app-react/pull/408) | **MXWAR-471** — Cap the template wizard's repayment fields at what Fineract stores | Dec 2026 |
| [#399](https://github.com/openMF/mifos-x-web-app-react/pull/399) | **MXWAR-468** — Add the Education Loan and Agriculture Loan templates | Dec 2026 |
| [#393](https://github.com/openMF/mifos-x-web-app-react/pull/393) | **MXWAR-433** — Add interest recalculation and switch on Auto and Consumer Durable | Dec 2026 |
| [#377](https://github.com/openMF/mifos-x-web-app-react/pull/377) | **MXWAR-455** — Let a template choose its loan schedule | Dec 2026 |
| [#363](https://github.com/openMF/mifos-x-web-app-react/pull/363) | **MXWAR-432** — Add the Two Wheeler Loan template | Dec 2026 |
| [#362](https://github.com/openMF/mifos-x-web-app-react/pull/362) | **MXWAR-391** — Add the loan product template wizard with Personal Loan | Dec 2026 |
| [#344](https://github.com/openMF/mifos-x-web-app-react/pull/344) | **MXWAR-390** — Port the loan product template config and payload builder | Dec 2026 |
| [#328](https://github.com/openMF/mifos-x-web-app-react/pull/328) | **MXWAR-372** — Add the payment allocation step to loan product creation | Dec 2026 |
| [#324](https://github.com/openMF/mifos-x-web-app-react/pull/324) | **MXWAR-360** — Add a template landing page for loan product creation | Dec 2026 |
| [#250](https://github.com/openMF/mifos-x-web-app-react/pull/250) | **MXWAR-218** — Fix Basic authentication for tenants other than default | Oct 2026 |

### Mobile Banking

| PR | What it did | Merged |
|:--|:--|:--|
| [#26](https://github.com/openMF/mobile-banking/pull/26) | **MX-897** — Feat(ios): add the iPhone project and build it on GitHub | Dec 2026 |
| [#25](https://github.com/openMF/mobile-banking/pull/25) | **MX-896** — Docs: require a video for changes to the app | Dec 2026 |
| [#24](https://github.com/openMF/mobile-banking/pull/24) | **MX-894** — Docs: add the demo users to the README and the release page | Dec 2026 |
| [#23](https://github.com/openMF/mobile-banking/pull/23) | **MX-894** — Feat: publish a demo APK on GitHub Releases | Dec 2026 |
| [#22](https://github.com/openMF/mobile-banking/pull/22) | **MX-858** — Docs: say Mifos X in the README | Dec 2026 |
| [#21](https://github.com/openMF/mobile-banking/pull/21) | **MX-858** — Docs: show where the gateway URL and the tenant are set | Dec 2026 |
| [#20](https://github.com/openMF/mobile-banking/pull/20) | **MX-858** — Feat: replace the app with the new Ionic 9, Angular 22 and Capacitor 8 version | Dec 2026 |

### Online Banking

| PR | What it did | Merged |
|:--|:--|:--|
| [#81](https://github.com/openMF/online-banking/pull/81) | Fix: report an expired session from any linked client in the savings list | Dec 2026 |
| [#79](https://github.com/openMF/online-banking/pull/79) | Feat: view loan details, schedule and transactions (MX-471) | Dec 2026 |
| [#76](https://github.com/openMF/online-banking/pull/76) | Feat: list my loans (MX-470) | Dec 2026 |
| [#75](https://github.com/openMF/online-banking/pull/75) | Feat: public loan simulation (MX-472) | Dec 2026 |
| [#74](https://github.com/openMF/online-banking/pull/74) | Feat: view savings account charges (MX-468) | Nov 2026 |
| [#72](https://github.com/openMF/online-banking/pull/72) | Feat: view savings account details and transactions (MX-467) | Nov 2026 |
| [#57](https://github.com/openMF/online-banking/pull/57) | Feat: list my savings accounts (MX-466) | Nov 2026 |

### Savings Plugin

| PR | What it did | Merged |
|:--|:--|:--|
| [#192](https://github.com/openMF/savings-plugin/pull/192) | **WEB-1747** — Cash allocation signature requests approved from the signer's session | Dec 2026 |
| [#191](https://github.com/openMF/savings-plugin/pull/191) | **WEB-1747** — Cash allocation day state, top-ups, vault settings and dual control | Dec 2026 |

### Zowe Explorer Vscode

| PR | What it did | Merged |
|:--|:--|:--|
| [#4482](https://github.com/zowe/zowe-explorer-vscode/pull/4482) | Fix: clarify wording of the update credentials prompts | Oct 2026 |
<!-- AUTO:TABLES:END -->

## GitHub Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/skyline-dark.svg">
  <img src="assets/skyline-light.svg" width="100%" alt="Contribution skyline: a year of GitHub contributions as a 3D isometric chart, with yearly total, busiest day and streaks">
</picture>

---

<div align="center">

**Open to software developer internships and full-time roles** — frontend, full-stack and data-heavy products.<br/>
[yousufffff.github.io](https://yousufffff.github.io) · [LinkedIn](https://www.linkedin.com/in/mohammed-yousuf-ansari-935388342/) · [ansariyousuf513@gmail.com](mailto:ansariyousuf513@gmail.com)

</div>
