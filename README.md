<!--
SPDX-FileCopyrightText: 2026 TRICORE contributors
SPDX-License-Identifier: Apache-2.0
-->

![OpenTrix Platform banner](docs/images/opentrix-platform-banner.svg)

<a id="en"></a>

# OpenTrix Platform

Open-source, self-hosted platform for building internal business applications from JSON manifests and a versioned REST API.

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-107269)](LICENSE)
[![Release: 2026.11 RC1](https://img.shields.io/badge/release-2026.11%20RC1-107269)](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/tag/candidate-2026.11-rc1)
[![Java 21](https://img.shields.io/badge/Java-21-344a58)](backend/build.gradle)
[![Spring Boot 3.5.16](https://img.shields.io/badge/Spring%20Boot-3.5.16-344a58)](backend/build.gradle)
[![CI on main](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/actions/workflows/ci.yml?query=branch%3Amain)

[Documentation](#documentation) · [Quickstart](#quick-start) · [API Reference](docs/api/openapi-v1.json) · [Releases](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases)

**Language / Ngôn ngữ** · [English](#en) · [Tiếng Việt](#tiếng-việt) · [Legacy Portal / Lịch sử upstream](#legacy-opentrix-demo-upstream-historical)

## What is OpenTrix?

An application manifest declares entities, validation, roles and workflows. The Platform registers that manifest and enforces its rules when users or machine identities call `/api/v1/apps`. Each application supplies its own interface and works with records through the API.

[RC1](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/tag/candidate-2026.11-rc1) is a source-only pre-release for local demonstration with synthetic data. See [Known Limitations](#known-limitations) for its production and security scope.

## Core Capabilities

| Capability | What RC1 provides |
| --- | --- |
| Manifest registration | Schema validation, versioned application registration and additive manifest upgrades |
| Identity and authorization | Keycloak OIDC, user and machine identities, application roles, `own`/`all` record scope and separation of duties |
| Records | Validated CRUD, paginated reads, search and optimistic version checks for writes |
| Workflow | Manifest-defined states, transitions, permitted actions and transition history |
| Audit | Append-only audit events under runtime privileges, with redaction of marked fields in audit payloads |

## System Architecture

```mermaid
flowchart LR
    ESM["OpenTrix ESM<br/>React + Node BFF"] -->|HTTPS| Caddy["Caddy ingress"]
    CLI["OpenTrix Procurement<br/>Python CLI"] -->|HTTPS| Caddy
    Caddy --> API["OpenTrix Platform<br/>REST /api/v1/apps"]
    API --> DB[("PostgreSQL<br/>opentrix_platform")]
    ESM -->|OIDC sign-in| IdP["Keycloak"]
    CLI -->|Client credentials| IdP
    API -->|OIDC discovery and JWKS| IdP
```

The diagram shows the Platform demo path. ESM and Procurement communicate with the Platform over HTTPS, and database access belongs to the Platform backend. The **Legacy Portal** in `frontend/` and `portal-bff/` serves the upstream IT Helpdesk through its own routes and schema. See the [Platform architecture](docs/candidate/ARCHITECTURE.md) and [historical upstream overview](#legacy-opentrix-demo-upstream-historical).

## Example Applications

| Application | Demonstrates | RC1 source |
| --- | --- | --- |
| [OpenTrix ESM](https://github.com/lexuanbao258-collab/opentrix-enterprise-demo) | IT Helpdesk queues and ticket workflows, plus HR Leave requests, manager approval and audit in one React UI with a Node BFF | [ESM release](https://github.com/lexuanbao258-collab/opentrix-enterprise-demo/releases/tag/candidate-2026.11-rc1) · `e1d6025` |
| [OpenTrix Procurement](https://github.com/lexuanbao258-collab/opentrix-procurement-demo) | Internal purchase requests, approvals and audit via an independent Python CLI using machine identities | [Procurement release](https://github.com/lexuanbao258-collab/opentrix-procurement-demo/releases/tag/candidate-2026.11-rc1) · `70ec5a6` |

![Vietnamese ESM interface showing the IT Helpdesk agent queue](https://raw.githubusercontent.com/lexuanbao258-collab/opentrix-enterprise-demo/7b191c509d671af22089756dc18c4f3e94e8d3eb/docs/evidence/m62/after/desktop-it-agent-queue.png)

*OpenTrix ESM contributors, M6.2 (`7b191c5`), 1280 × 800, synthetic data. [Screenshot evidence](https://github.com/lexuanbao258-collab/opentrix-enterprise-demo/blob/7b191c509d671af22089756dc18c4f3e94e8d3eb/docs/evidence/M62-evidence.md).*

## Quick Start

Use Git, a POSIX shell (Git Bash on Windows), and Docker with Linux containers and Compose 2.24.4+. For ESM, use Node.js 22.12+ and OpenSSL. For Procurement, use Python 3.10+. See the [setup and host requirements](docs/candidate/QUICKSTART.md#1-environment).

```bash
git clone https://github.com/lexuanbao258-collab/opentrix-v1-candidate.git
cd opentrix-v1-candidate
git checkout --detach 89f17a75df50cd84f7ede9cb095130bcfadc8516
```

1. Follow the [RC1 Quickstart](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/download/candidate-2026.11-rc1/QUICKSTART.md) to run the ESM browser demo or the Procurement CLI with the pinned application commits.
2. Confirm that Keycloak is healthy and the manifest registration job has completed. For API requests, use `localhost` and trust the local Caddy CA. See [health and verification commands](docs/candidate/QUICKSTART.md#7-health-and-verification-commands).
3. Use the [RC1 demo guide](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/download/candidate-2026.11-rc1/DEMO.md) to exercise a workflow end to end.

## Technology Stack

| Layer | RC1 versions and components |
| --- | --- |
| Platform API | Java 21, Spring Boot 3.5.16, Gradle 8.14.3 |
| Persistence | PostgreSQL 17.11, Flyway, JDBC |
| Identity | Keycloak 26.8.0, OpenID Connect |
| Local deployment | Docker Compose 2.24.4+, Caddy 2.10.2 with a local CA |
| Example clients | ESM with React 19, TypeScript and a Node.js BFF. Procurement with the Python standard library |

## Project Structure

| Path | Purpose |
| --- | --- |
| [`backend/…/platform/`](backend/src/main/java/com/tricore/dxos/platform/) | Platform API, manifest validation, registry, records and access control |
| [`backend/…/db/platform/`](backend/src/main/resources/db/platform/) | Flyway migrations for `opentrix_platform` |
| [`apps/`](apps/) · [manifest schema](backend/src/main/resources/platform/app-manifest.schema.json) | Example manifests and the `candidate-v1` schema |
| [`clients/opentrix-cli/`](clients/opentrix-cli/) | Minimal Node.js API client |
| [`infra/`](infra/) | Compose, Keycloak and local ingress configuration |
| [`docs/candidate/`](docs/candidate/) · [`docs/api/`](docs/api/) | Platform documentation and OpenAPI contract |
| [`frontend/`](frontend/) · [`portal-bff/`](portal-bff/) | Upstream Legacy Portal UI and Spring Boot BFF |

## Documentation

- [Platform overview](docs/candidate/README.md), [architecture](docs/candidate/ARCHITECTURE.md) and [candidate baseline ADR](docs/08-decisions/ADR-C001-candidate-platform-baseline.md)
- [Developer guide](docs/candidate/DEVELOPER-GUIDE.md), [API guide](docs/candidate/API-GUIDE.md) and [OpenAPI v1 reference](docs/api/openapi-v1.json)
- [Local setup and troubleshooting](docs/candidate/QUICKSTART.md), [security and limitations](docs/candidate/SECURITY-LIMITATIONS.md) and [validation evidence](docs/candidate/VALIDATION.md)

## Testing and Validation

The [RC1 release notes](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/tag/candidate-2026.11-rc1) record 109 focused Platform checks, ESM unit and Playwright coverage, and 12 live Procurement checks plus restart persistence. Both applications ran with zero changes to the frozen Platform runtime at [`f401b6e`](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/commit/f401b6e79930a1386e71e92a91ae6a909cfa1e59). See the [recorded RC1 CI run](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/actions/runs/45996438985), [release checksums](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/download/candidate-2026.11-rc1/SHA256SUMS) and [milestone evidence](docs/candidate/VALIDATION.md).

## Known Limitations

- One organization per deployment. The demo uses loopback, Keycloak development mode, a local CA and in-memory ESM sessions. The Platform demo path has no rate limiting.
- Manifest evolution is additive. Audit redaction applies to audit payloads. Record visibility follows application and record permissions.
- Live release validation used Windows 11, Docker Desktop and Chromium. Independent security and load testing, high availability and tested backup and restore remain outside the verified scope.

Use synthetic data. See the [full threat model and limitations](docs/candidate/SECURITY-LIMITATIONS.md).

## Contributing

Follow the [contribution guide](CONTRIBUTING.md) for owner review, SPDX/REUSE, AI disclosure and secrets handling. Use the [security reporting policy](SECURITY.md) for vulnerabilities. Keep contributions within the candidate's frozen runtime scope.

## License and Attribution

Copyright © 2026 TRICORE contributors. Source is licensed under the [Apache License 2.0](LICENSE). Third-party components retain their own terms. See [NOTICE](NOTICE) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

This independent candidate descends from [upstream `e7cd26a`](https://github.com/tricore-opentrix/opentrix/tree/e7cd26a6eac38bbd15ed5855ca1d5259b287b65d) and carries no upstream approval. The candidate manifest frame adapts Phan Hai Yen's Apache-2.0 work at `1ec99ad`. [NOTICE](NOTICE) and the [RC1 release notes](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/tag/candidate-2026.11-rc1) document authorship and AI assistance. Upstream history and copyright notices are preserved. See the [historical Legacy Portal README](#legacy-opentrix-demo-upstream-historical).

---

## Tiếng Việt

[Tài liệu](#tài-liệu) · [Chạy nhanh](#chạy-nhanh) · [Tham chiếu API](docs/api/openapi-v1.json) · [Bản phát hành](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases) · [English](#en)

### OpenTrix là gì?

OpenTrix Platform là nền tảng mã nguồn mở tự lưu trữ để xây dựng ứng dụng nghiệp vụ nội bộ. Manifest JSON khai báo thực thể, quy tắc kiểm tra dữ liệu, vai trò và quy trình. Platform đăng ký manifest và thực thi các quy tắc qua REST API có phiên bản tại `/api/v1/apps`. Mỗi ứng dụng tự cung cấp giao diện và thao tác bản ghi qua API.

[RC1](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/tag/candidate-2026.11-rc1) là bản tiền phát hành chỉ phân phối mã nguồn để trình diễn cục bộ với dữ liệu tổng hợp. Xem [giới hạn](#giới-hạn-đã-biết) về phạm vi kiểm chứng và vận hành.

### Năng lực cốt lõi

| Năng lực | Phạm vi RC1 |
| --- | --- |
| Đăng ký manifest | Kiểm tra schema, đăng ký ứng dụng theo phiên bản và nâng cấp manifest theo hướng bổ sung |
| Định danh và phân quyền | Keycloak OIDC, danh tính người dùng và máy, vai trò theo ứng dụng, quyền bản ghi `own`/`all` và phân tách nhiệm vụ |
| Bản ghi | CRUD có kiểm tra dữ liệu, phân trang, tìm kiếm và kiểm soát phiên bản khi ghi |
| Quy trình | Trạng thái, bước chuyển, thao tác được phép và lịch sử chuyển trạng thái theo manifest |
| Nhật ký kiểm toán | Quyền runtime chỉ cho phép đọc và thêm sự kiện. Trường đánh dấu nhạy cảm được che trong dữ liệu audit |

### Kiến trúc hệ thống

ESM và Procurement gọi Platform qua HTTPS. Backend Spring Boot truy cập schema `opentrix_platform` trên PostgreSQL và dùng Keycloak để xác thực. **Legacy Portal** trong `frontend/` và `portal-bff/` phục vụ IT Helpdesk kế thừa qua tuyến API và schema riêng. Xem [sơ đồ hệ thống](#system-architecture), [tài liệu kiến trúc](docs/candidate/ARCHITECTURE.md) và [tổng quan Legacy Portal](#tổng-quan).

### Ứng dụng ví dụ

| Ứng dụng | Nghiệp vụ | Mã nguồn RC1 |
| --- | --- | --- |
| [OpenTrix ESM](https://github.com/lexuanbao258-collab/opentrix-enterprise-demo) | Hàng đợi và quy trình phiếu IT Helpdesk, yêu cầu nghỉ phép, duyệt và kiểm toán HR Leave | [Bản phát hành ESM](https://github.com/lexuanbao258-collab/opentrix-enterprise-demo/releases/tag/candidate-2026.11-rc1) · `e1d6025` |
| [OpenTrix Procurement](https://github.com/lexuanbao258-collab/opentrix-procurement-demo) | Yêu cầu mua sắm nội bộ, phê duyệt và kiểm toán qua CLI Python dùng danh tính máy | [Bản phát hành Procurement](https://github.com/lexuanbao258-collab/opentrix-procurement-demo/releases/tag/candidate-2026.11-rc1) · `70ec5a6` |

[Ảnh hàng đợi IT Helpdesk ở trên](#example-applications) chụp từ ESM M6.2 (`7b191c5`) với dữ liệu tổng hợp.

### Chạy nhanh

Cần Git, shell POSIX (Git Bash trên Windows), Docker chạy Linux container và Compose 2.24.4 trở lên. ESM cần Node.js 22.12 trở lên và OpenSSL. Procurement cần Python 3.10 trở lên. Xem [yêu cầu môi trường](docs/candidate/QUICKSTART.md#1-environment).

1. [Clone Platform và checkout đúng commit RC1](#quick-start).
2. Dùng [Quickstart của RC1](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/download/candidate-2026.11-rc1/QUICKSTART.md) để chạy ESM trên trình duyệt hoặc CLI Procurement với commit ứng dụng đã ghim.
3. [Kiểm tra Keycloak và bước đăng ký manifest](docs/candidate/QUICKSTART.md#7-health-and-verification-commands). Khi gọi API, dùng `localhost` và CA cục bộ của Caddy. Thử một quy trình đầy đủ theo [hướng dẫn demo RC1](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/download/candidate-2026.11-rc1/DEMO.md).

### Công nghệ

Platform dùng Java 21, Spring Boot 3.5.16 và Gradle 8.14.3. PostgreSQL 17.11 lưu dữ liệu qua JDBC và Flyway quản lý migration. Bản demo dùng Keycloak 26.8.0, Docker Compose 2.24.4 trở lên và Caddy 2.10.2. ESM dùng React 19, TypeScript và Node.js BFF. Procurement dùng thư viện chuẩn Python.

### Cấu trúc dự án

- [`backend/…/platform/`](backend/src/main/java/com/tricore/dxos/platform/) chứa lõi Platform và [`backend/…/db/platform/`](backend/src/main/resources/db/platform/) chứa migration của Platform.
- [`apps/`](apps/) chứa manifest mẫu, [`clients/opentrix-cli/`](clients/opentrix-cli/) chứa client Node.js và [`infra/`](infra/) chứa cấu hình demo.
- [`docs/candidate/`](docs/candidate/) chứa tài liệu Platform và [`docs/api/`](docs/api/) chứa hợp đồng OpenAPI. [`frontend/`](frontend/) và [`portal-bff/`](portal-bff/) chứa Legacy Portal.

### Tài liệu

- [Tổng quan Platform](docs/candidate/README.md), [kiến trúc](docs/candidate/ARCHITECTURE.md) và [ADR của candidate](docs/08-decisions/ADR-C001-candidate-platform-baseline.md)
- [Hướng dẫn phát triển](docs/candidate/DEVELOPER-GUIDE.md), [hướng dẫn API](docs/candidate/API-GUIDE.md) và [hợp đồng OpenAPI v1](docs/api/openapi-v1.json)
- [Thiết lập và xử lý lỗi cục bộ](docs/candidate/QUICKSTART.md), [bảo mật và giới hạn](docs/candidate/SECURITY-LIMITATIONS.md) và [bằng chứng kiểm chứng](docs/candidate/VALIDATION.md)

### Kiểm thử và kiểm chứng

[Ghi chú RC1](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/tag/candidate-2026.11-rc1) ghi nhận 109 kiểm thử Platform chọn lọc, kết quả unit test và Playwright của ESM, 12 kiểm thử live Procurement và kiểm tra dữ liệu sau restart. Hai ứng dụng chạy với 0 thay đổi runtime Platform đã đóng băng tại `f401b6e`. Xem [CI của RC1](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/actions/runs/45996438985), [checksum phát hành](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/download/candidate-2026.11-rc1/SHA256SUMS) và [bằng chứng theo mốc](docs/candidate/VALIDATION.md).

### Giới hạn đã biết

- Mỗi triển khai phục vụ một tổ chức. Demo chạy trên loopback, dùng Keycloak ở chế độ phát triển, CA cục bộ và phiên ESM trong bộ nhớ. Tuyến demo Platform chưa giới hạn tần suất.
- Manifest chỉ hỗ trợ nâng cấp theo hướng bổ sung. Việc che dữ liệu nhạy cảm áp dụng cho dữ liệu audit. Quyền ứng dụng và bản ghi quyết định ai được đọc bản ghi.
- Kiểm chứng live dùng Windows 11, Docker Desktop và Chromium. Kiểm thử bảo mật độc lập, kiểm thử tải, tính sẵn sàng cao và quy trình sao lưu, khôi phục đã kiểm chứng nằm ngoài phạm vi.

Chỉ dùng dữ liệu tổng hợp. Xem [mô hình đe dọa và danh sách giới hạn đầy đủ](docs/candidate/SECURITY-LIMITATIONS.md).

### Đóng góp

Theo [hướng dẫn đóng góp](CONTRIBUTING.md) về owner review, SPDX/REUSE, công bố hỗ trợ AI và bảo vệ bí mật. Báo cáo lỗ hổng theo [chính sách bảo mật](SECURITY.md). Tuân thủ phạm vi đóng băng runtime của candidate.

### Giấy phép và ghi công

Bản quyền © 2026 TRICORE contributors. Mã nguồn theo [Apache License 2.0](LICENSE). Thành phần bên thứ ba giữ điều khoản riêng. Xem [NOTICE](NOTICE) và [thông báo bên thứ ba](THIRD-PARTY-NOTICES.md).

Candidate độc lập phát triển từ [upstream `e7cd26a`](https://github.com/tricore-opentrix/opentrix/tree/e7cd26a6eac38bbd15ed5855ca1d5259b287b65d) và chưa có phê duyệt upstream. Khung manifest kế thừa phần việc của Phan Hai Yen tại `1ec99ad` theo Apache-2.0. [NOTICE](NOTICE) và [ghi chú RC1](https://github.com/lexuanbao258-collab/opentrix-v1-candidate/releases/tag/candidate-2026.11-rc1) ghi rõ tác giả và phần hỗ trợ AI. Lịch sử và bản quyền upstream được giữ nguyên trong [phần Legacy Portal bên dưới](#legacy-opentrix-demo-upstream-historical).

---

## Legacy OpenTrix demo (upstream, historical)

Everything from here to the end of this file is the upstream v0.2.0 README for the IT Helpdesk demo, kept as written.
Its links to `github.com/tricore-opentrix/opentrix` point to the upstream project. It does not describe the candidate
Platform; use the section above for that.

## Overview

OpenTrix is an open-source platform for building internal service applications on a shared core,
licensed under the [Apache License 2.0](https://github.com/tricore-opentrix/opentrix/blob/main/LICENSE). The core provides identity, an API gateway,
workflow and data; each application defines only its own business rules. The first application
is **IT Helpdesk**: submitting, triaging, assigning, resolving and confirming IT support requests.

Start with [running it locally](#run-locally), then read the [architecture](https://github.com/tricore-opentrix/opentrix/blob/main/docs/ARCHITECTURE.md),
[API reference](https://github.com/tricore-opentrix/opentrix/blob/main/docs/API.md) and [deployment guide](https://github.com/tricore-opentrix/opentrix/blob/main/docs/DEPLOYMENT.md). Contributors:
[CONTRIBUTING.md](https://github.com/tricore-opentrix/opentrix/blob/main/CONTRIBUTING.md).

> OpenTrix is the product name. Internal identifiers such as the Java package `com.tricore.dxos`
> and existing configuration keys intentionally keep their current names; this does not change
> any integration contract.

## Releases and roadmap

- **v0.2.0 — released on 17 November 2026:** [stable GitHub release](https://github.com/tricore-opentrix/opentrix/releases/tag/v0.2.0), distributed **source-only**. The release includes the source archive and checksums, not prebuilt backend JARs, frontend `dist`, or Docker/GHCR images. Docker images for the local demo are built from source.
- **v0.3.0 — planned, not released:** follow-up integration and verification work. Flowable BPMN ([ADR-009](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-009-modular-monolith-flowable.md)) and S3-compatible storage ([ADR-016](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-016-s3-compatible-storage.md)) remain unshipped; the ADRs describe decisions, not deployed functionality. Scope and readiness depend on their implementation and test gates.

## Current scope

| Area             | Available in the source                                                                                                                                                                                                                                                                                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IT Helpdesk      | Create, triage, assign, start, resolve and confirm requests; list, detail and activity history; 9 HTTP operations                                                                                                                                                                                                                                                       |
| Identity         | Keycloak OIDC; Portal BFF with Authorization Code + PKCE, server-side session and CSRF protection; the backend validates JWT issuer, audience and signature                                                                                                                                                                                                             |
| Authorization    | Scoped per tenant and per request; business roles are stored in the database, never taken from client headers                                                                                                                                                                                                                                                           |
| Workflow         | Shared definitions, versions, transitions and history; optimistic version checks prevent lost updates                                                                                                                                                                                                                                                                   |
| API gateway      | Optional Apache APISIX gateway overlay for the local demo (`--gateway` / `-Gateway`): JWKS token validation, rate limiting, forwarded-header normalization                                                                                                                                                                                                                                                                         |
| Data             | PostgreSQL 17, Flyway migrations, least-privilege schemas and roles                                                                                                                                                                                                                                                                                                     |
| User interface   | Vietnamese React Portal for three roles; a MOCK mode for UI work without a backend                                                                                                                                                                                                                                                                                      |
| Local deployment | One command builds and starts the whole stack from source with Docker on Windows, Linux and macOS                                                                                                                                                                                                                                                                       |
| Not provided yet | Flowable BPMN engine ([ADR-009](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-009-modular-monolith-flowable.md)), S3-compatible file storage ([ADR-016](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-016-s3-compatible-storage.md)), Facility application, notifications, reports, production deployment |

Repository code alone is not evidence of a production-ready service: identity, gateway and
database configuration must be verified and hardened in your own environment. See
[DEPLOYMENT.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/DEPLOYMENT.md) and [SECURITY.md](https://github.com/tricore-opentrix/opentrix/blob/main/SECURITY.md).

### IT Helpdesk roles

| Role        | Can                                                            |
| ----------- | -------------------------------------------------------------- |
| Employee    | Submit requests, follow their own requests, confirm completion |
| Coordinator | Triage new requests, assign technicians, monitor all requests  |
| Technician  | Start work on assigned requests, record the resolution         |

One account may hold several roles. Action buttons appear only when the server allows them.

Request lifecycle: **Submitted → Triaged → In progress → Awaiting confirmation → Completed**.

## Repository map

| Path                                                                               | Responsibility                                                                        | Start with                                                                                          |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [`backend/`](https://github.com/tricore-opentrix/opentrix/tree/main/backend)       | Java 21 / Spring Boot; Identity, Workflow and Data core plus the Helpdesk application | [backend/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/backend/README.md)       |
| [`portal-bff/`](https://github.com/tricore-opentrix/opentrix/tree/main/portal-bff) | Spring Boot; OIDC login, session, CSRF and API forwarding for the browser             | [portal-bff/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/portal-bff/README.md) |
| [`frontend/`](https://github.com/tricore-opentrix/opentrix/tree/main/frontend)     | React + TypeScript + Vite; IT Helpdesk Portal                                         | [frontend/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/frontend/README.md)     |
| [`infra/`](https://github.com/tricore-opentrix/opentrix/tree/main/infra)           | Docker Compose, Keycloak realm, APISIX configuration, local deployment scripts        | [infra/demo/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/infra/demo/README.md) |
| [`scripts/`](https://github.com/tricore-opentrix/opentrix/tree/main/scripts)       | Local checks, license compliance, release packaging                                   | [scripts/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/scripts/README.md)       |
| [`docs/`](https://github.com/tricore-opentrix/opentrix/tree/main/docs)             | Architecture, API, integration, testing, deployment, architecture decisions (ADR)     | [docs/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/README.md)             |

## Architecture

![OpenTrix architecture](docs/diagrams/architecture-en.svg)

The backend is a **modular monolith**: core and application modules run in one Spring Boot
process, with dependency boundaries enforced by ArchUnit. The browser never holds an access token;
the Portal BFF keeps tokens server-side and calls the backend through the optional APISIX gateway
in the documented `--gateway` / `-Gateway` demo mode. The current workflow engine is `internal`. Embedded
Flowable ([ADR-009](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-009-modular-monolith-flowable.md)) and S3-compatible
object storage ([ADR-016](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-016-s3-compatible-storage.md)) are being
integrated and are not yet in the current release. Details: [ARCHITECTURE.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/ARCHITECTURE.md).

## Run locally

Requirements: Git and Docker with Compose 2.24 or later; on Windows, **PowerShell 7.4 or later**
(`winget install --id Microsoft.PowerShell`).

```bash
git clone https://github.com/tricore-opentrix/opentrix.git
cd opentrix
git checkout --detach e7cd26a6eac38bbd15ed5855ca1d5259b287b65d

# Linux / macOS
bash infra/demo/demo-up.sh --gateway

# Windows (PowerShell 7)
pwsh -File infra/demo/demo-up.ps1 -Gateway -TrustCa
```

The first run builds every image from source, which takes a few minutes. When it finishes, the
script prints a health check for each component. Open **https://localhost:8443** and sign in with
one of the sample accounts:

| Account            | Role        |
| ------------------ | ----------- |
| `employee-demo`    | Employee    |
| `coordinator-demo` | Coordinator |
| `worker-demo`      | Technician  |

Passwords are generated into `infra/.env`, which is never committed. To switch roles, select
**Sign out** and sign in with another account.

| Command                                         | Effect                     |
| ----------------------------------------------- | -------------------------- |
| `demo-down.ps1` / `demo-down.sh`                | Stop and keep data         |
| `demo-down.ps1 -Reset` / `demo-down.sh --reset` | Stop and delete local data |

Ports, troubleshooting and HTTPS certificate trust: [infra/demo/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/infra/demo/README.md).

### UI without a backend

```bash
cd frontend
npm ci
npm run dev        # http://127.0.0.1:5173, sample data, labelled MOCK
```

Requires Node.js 22.12 or later.

## Working on the code

| Part       | Build and check                                                            |
| ---------- | -------------------------------------------------------------------------- |
| Backend    | `cd backend && ./gradlew test build` (Windows: `.\gradlew.bat test build`) |
| Portal BFF | `./backend/gradlew -p portal-bff test build`                               |
| Frontend   | `cd frontend && npm ci && npm test && npm run build`                       |
| Licensing  | CI runs REUSE/SPDX checks on every pull request                            |

**Building from a source archive:** the `./gradlew` / `gradlew.bat` commands above apply to a Git
checkout. Source archives do not include `gradle-wrapper.jar`; install Gradle 8.14.3 and JDK 21,
then run `gradle -p backend test build` and `gradle -p portal-bff test build`. CI verifies that an
extracted archive builds without `.git`. See [RELEASE.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/RELEASE.md).

Full guides: [DEVELOPMENT.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/DEVELOPMENT.md) and [TESTING.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/TESTING.md).

## Further reading

- [Documentation index](https://github.com/tricore-opentrix/opentrix/blob/main/docs/README.md): pick a guide by task.
- [Releases](https://github.com/tricore-opentrix/opentrix/releases) and [changelog](https://github.com/tricore-opentrix/opentrix/blob/main/CHANGELOG.md).
- [Architecture](https://github.com/tricore-opentrix/opentrix/blob/main/docs/ARCHITECTURE.md) · [API](https://github.com/tricore-opentrix/opentrix/blob/main/docs/API.md) · [Integrating a new application](https://github.com/tricore-opentrix/opentrix/blob/main/docs/INTEGRATION.md)
- [Deployment](https://github.com/tricore-opentrix/opentrix/blob/main/docs/DEPLOYMENT.md) · [Release](https://github.com/tricore-opentrix/opentrix/blob/main/docs/RELEASE.md) · [Licensing and open source](https://github.com/tricore-opentrix/opentrix/blob/main/docs/OPEN_SOURCE.md)
- [Architecture decisions (ADR)](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/README.md) · [Glossary](https://github.com/tricore-opentrix/opentrix/blob/main/GLOSSARY.md)
- [Contributing](https://github.com/tricore-opentrix/opentrix/blob/main/CONTRIBUTING.md) · [Governance](https://github.com/tricore-opentrix/opentrix/blob/main/GOVERNANCE.md) · [Security](https://github.com/tricore-opentrix/opentrix/blob/main/SECURITY.md)

## License

OpenTrix is licensed under the [Apache License 2.0](https://github.com/tricore-opentrix/opentrix/blob/main/LICENSE), copyright 2026 TRICORE
contributors; see [NOTICE](https://github.com/tricore-opentrix/opentrix/blob/main/NOTICE). Third-party libraries, container images and bundled services
keep their own licenses; see [THIRD-PARTY-NOTICES.md](https://github.com/tricore-opentrix/opentrix/blob/main/THIRD-PARTY-NOTICES.md). Every file carries
license information following the [REUSE](https://reuse.software/) specification.

---

<a id="vi"></a>

## Tổng quan

OpenTrix là nền tảng nguồn mở để xây dựng các ứng dụng dịch vụ nội bộ trên một lõi dùng chung,
phát hành theo [Apache License 2.0](https://github.com/tricore-opentrix/opentrix/blob/main/LICENSE). Lõi cung cấp định danh, cổng API, quy trình
(workflow) và dữ liệu; mỗi ứng dụng chỉ định nghĩa nghiệp vụ của mình. Ứng dụng đầu tiên là
**IT Helpdesk**: tiếp nhận, phân công, xử lý và xác nhận yêu cầu hỗ trợ IT.

Bắt đầu từ [chạy cục bộ](#chạy-cục-bộ), sau đó xem [kiến trúc](https://github.com/tricore-opentrix/opentrix/blob/main/docs/ARCHITECTURE.md),
[tham chiếu API](https://github.com/tricore-opentrix/opentrix/blob/main/docs/API.md) và [hướng dẫn triển khai](https://github.com/tricore-opentrix/opentrix/blob/main/docs/DEPLOYMENT.md). Người đóng góp:
[CONTRIBUTING.md](https://github.com/tricore-opentrix/opentrix/blob/main/CONTRIBUTING.md).

> OpenTrix là tên sản phẩm. Các định danh nội bộ như package Java `com.tricore.dxos` và các khóa
> cấu hình hiện có được cố ý giữ nguyên; điều này không thay đổi hợp đồng tích hợp nào.

## Phiên bản và lộ trình

- **v0.2.0 — đã phát hành ngày 17/11/2026:** [GitHub Release chính thức, không phải pre-release](https://github.com/tricore-opentrix/opentrix/releases/tag/v0.2.0), phạm vi **SOURCE-ONLY**. Bản phát hành gồm gói mã nguồn và checksum; không phân phối JAR backend dựng sẵn, frontend `dist`, hoặc Docker/GHCR image. Image demo cục bộ được build từ mã nguồn.
- **v0.3.0 — dự kiến, chưa phát hành:** công việc tích hợp và kiểm chứng tiếp theo. Flowable BPMN ([ADR-009](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-009-modular-monolith-flowable.md)) và lưu trữ tương thích S3 ([ADR-016](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-016-s3-compatible-storage.md)) chưa được phát hành; ADR mô tả quyết định kiến trúc, không phải bằng chứng đã triển khai. Phạm vi và mức sẵn sàng còn phụ thuộc các bước hiện thực và kiểm thử.

## Phạm vi hiện tại

| Lĩnh vực          | Đã có trong mã nguồn                                                                                                                                                                                                                                                                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| IT Helpdesk       | Tạo yêu cầu, tiếp nhận, phân công, bắt đầu xử lý, ghi kết quả, xác nhận hoàn thành; danh sách, chi tiết, lịch sử xử lý; 9 thao tác HTTP                                                                                                                                                                                                                      |
| Định danh         | Keycloak OIDC; Portal BFF dùng Authorization Code + PKCE, phiên phía server, chống CSRF; backend kiểm JWT (issuer, audience, chữ ký)                                                                                                                                                                                                                         |
| Phân quyền        | Theo tổ chức (tenant) và từng yêu cầu; vai trò nghiệp vụ lưu trong cơ sở dữ liệu, không lấy từ header do client gửi                                                                                                                                                                                                                                          |
| Quy trình         | Định nghĩa, phiên bản, chuyển trạng thái và lịch sử dùng chung cho mọi ứng dụng; chặn ghi đè đồng thời bằng phiên bản                                                                                                                                                                                                                                        |
| Cổng API          | Apache APISIX tùy chọn trong demo cục bộ (`--gateway` / `-Gateway`): kiểm token qua JWKS, giới hạn tần suất, chuẩn hóa header chuyển tiếp                                                                                                                                                                                                                                                                   |
| Dữ liệu           | PostgreSQL 17, migration Flyway, tách schema và tài khoản theo quyền tối thiểu                                                                                                                                                                                                                                                                               |
| Giao diện         | Portal React tiếng Việt cho ba vai trò; chế độ MOCK để làm giao diện không cần backend                                                                                                                                                                                                                                                                       |
| Triển khai cục bộ | Một lệnh dựng toàn bộ hệ thống từ mã nguồn bằng Docker trên Windows, Linux, macOS                                                                                                                                                                                                                                                                            |
| Chưa cung cấp     | Engine BPMN Flowable ([ADR-009](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-009-modular-monolith-flowable.md)), lưu tệp tương thích S3 ([ADR-016](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-016-s3-compatible-storage.md)), ứng dụng Facility, thông báo, báo cáo, triển khai production |

Chỉ có mã nguồn trong repo chưa phải là bằng chứng dịch vụ sẵn sàng cho production: cấu hình định
danh, cổng API và cơ sở dữ liệu phải được kiểm chứng và gia cố trong môi trường của riêng bạn. Xem
[DEPLOYMENT.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/DEPLOYMENT.md) và [SECURITY.md](https://github.com/tricore-opentrix/opentrix/blob/main/SECURITY.md).

### Vai trò trong IT Helpdesk

| Vai trò        | Làm được                                                                 |
| -------------- | ------------------------------------------------------------------------ |
| Nhân viên      | Gửi yêu cầu, theo dõi yêu cầu của mình, xác nhận khi đã xử lý xong       |
| Điều phối viên | Tiếp nhận yêu cầu mới, phân công kỹ thuật viên, theo dõi toàn bộ yêu cầu |
| Kỹ thuật viên  | Bắt đầu xử lý yêu cầu được giao, ghi kết quả xử lý                       |

Một tài khoản có thể giữ nhiều vai trò. Nút thao tác trên giao diện chỉ hiện khi máy chủ cho phép.

Vòng đời yêu cầu: **Mới gửi → Đã tiếp nhận → Đang xử lý → Chờ xác nhận → Hoàn thành**.

## Sơ đồ kho mã

| Đường dẫn                                                                          | Trách nhiệm                                                                | Bắt đầu đọc                                                                                         |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [`backend/`](https://github.com/tricore-opentrix/opentrix/tree/main/backend)       | Java 21 / Spring Boot; lõi Identity, Workflow, Data và ứng dụng Helpdesk   | [backend/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/backend/README.md)       |
| [`portal-bff/`](https://github.com/tricore-opentrix/opentrix/tree/main/portal-bff) | Spring Boot; đăng nhập OIDC, phiên, CSRF, chuyển tiếp API cho trình duyệt  | [portal-bff/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/portal-bff/README.md) |
| [`frontend/`](https://github.com/tricore-opentrix/opentrix/tree/main/frontend)     | React + TypeScript + Vite; Portal IT Helpdesk                              | [frontend/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/frontend/README.md)     |
| [`infra/`](https://github.com/tricore-opentrix/opentrix/tree/main/infra)           | Docker Compose, realm Keycloak, cấu hình APISIX, script triển khai cục bộ  | [infra/demo/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/infra/demo/README.md) |
| [`scripts/`](https://github.com/tricore-opentrix/opentrix/tree/main/scripts)       | Công cụ kiểm tra cục bộ, tuân thủ giấy phép, đóng gói phát hành            | [scripts/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/scripts/README.md)       |
| [`docs/`](https://github.com/tricore-opentrix/opentrix/tree/main/docs)             | Kiến trúc, API, tích hợp, kiểm thử, triển khai, quyết định kiến trúc (ADR) | [docs/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/README.md)             |

## Kiến trúc

![Kiến trúc OpenTrix](docs/diagrams/architecture-vi.svg)

Backend là một **modular monolith**: các mô-đun lõi và ứng dụng chạy chung một tiến trình Spring
Boot, ranh giới phụ thuộc được kiểm bằng ArchUnit. Trình duyệt không giữ access token; Portal BFF
giữ token phía server và gọi backend qua APISIX khi bật tùy chọn demo `--gateway` / `-Gateway`.
Workflow hiện sử dụng engine `internal`. Flowable nhúng
([ADR-009](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-009-modular-monolith-flowable.md)) và lưu trữ đối tượng tương thích
S3 ([ADR-016](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/ADR-016-s3-compatible-storage.md)) đang được tích hợp, chưa có trong
bản phát hành hiện tại. Chi tiết: [ARCHITECTURE.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/ARCHITECTURE.md).

## Chạy cục bộ

Yêu cầu: Git, Docker kèm Compose 2.24 trở lên; trên Windows cần **PowerShell 7.4 trở lên**
(`winget install --id Microsoft.PowerShell`).

```bash
git clone https://github.com/tricore-opentrix/opentrix.git
cd opentrix
git checkout --detach e7cd26a6eac38bbd15ed5855ca1d5259b287b65d

# Linux / macOS
bash infra/demo/demo-up.sh --gateway

# Windows (PowerShell 7)
pwsh -File infra/demo/demo-up.ps1 -Gateway -TrustCa
```

Lần chạy đầu build toàn bộ image từ mã nguồn, mất vài phút. Khi xong, script in kết quả kiểm tra
từng thành phần. Mở **https://localhost:8443** và đăng nhập bằng một trong các tài khoản mẫu:

| Tài khoản          | Vai trò        |
| ------------------ | -------------- |
| `employee-demo`    | Nhân viên      |
| `coordinator-demo` | Điều phối viên |
| `worker-demo`      | Kỹ thuật viên  |

Mật khẩu được sinh vào `infra/.env` (không đưa lên Git). Để đổi vai trò, chọn **Đăng xuất** rồi
đăng nhập bằng tài khoản khác.

| Lệnh                                            | Tác dụng                   |
| ----------------------------------------------- | -------------------------- |
| `demo-down.ps1` / `demo-down.sh`                | Dừng, giữ dữ liệu          |
| `demo-down.ps1 -Reset` / `demo-down.sh --reset` | Dừng và xóa dữ liệu cục bộ |

Cổng, xử lý lỗi thường gặp và tin cậy chứng chỉ HTTPS: [infra/demo/README.md](https://github.com/tricore-opentrix/opentrix/blob/main/infra/demo/README.md).

### Xem giao diện không cần backend

```bash
cd frontend
npm ci
npm run dev        # http://127.0.0.1:5173, dữ liệu mẫu, có nhãn MOCK
```

Cần Node.js 22.12 trở lên.

## Làm việc với mã nguồn

| Phần       | Build và kiểm tra                                                          |
| ---------- | -------------------------------------------------------------------------- |
| Backend    | `cd backend && ./gradlew test build` (Windows: `.\gradlew.bat test build`) |
| Portal BFF | `./backend/gradlew -p portal-bff test build`                               |
| Frontend   | `cd frontend && npm ci && npm test && npm run build`                       |
| Giấy phép  | CI chạy kiểm tra REUSE/SPDX trên mọi pull request                          |

**Build từ gói mã nguồn:** các lệnh `./gradlew` / `gradlew.bat` ở bảng trên dành cho bản Git
checkout. Gói mã nguồn không kèm `gradle-wrapper.jar`; cần cài Gradle 8.14.3 và JDK 21, rồi chạy
`gradle -p backend test build` và `gradle -p portal-bff test build`. CI kiểm tra gói đã giải nén
build được mà không cần `.git`. Xem [RELEASE.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/RELEASE.md).

Hướng dẫn đầy đủ: [DEVELOPMENT.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/DEVELOPMENT.md) và [TESTING.md](https://github.com/tricore-opentrix/opentrix/blob/main/docs/TESTING.md).

## Đọc thêm

- [Mục lục tài liệu](https://github.com/tricore-opentrix/opentrix/blob/main/docs/README.md): chọn tài liệu theo việc cần làm.
- [Các bản phát hành](https://github.com/tricore-opentrix/opentrix/releases) và [nhật ký thay đổi](https://github.com/tricore-opentrix/opentrix/blob/main/CHANGELOG.md).
- [Kiến trúc](https://github.com/tricore-opentrix/opentrix/blob/main/docs/ARCHITECTURE.md) · [API](https://github.com/tricore-opentrix/opentrix/blob/main/docs/API.md) · [Tích hợp ứng dụng mới](https://github.com/tricore-opentrix/opentrix/blob/main/docs/INTEGRATION.md)
- [Triển khai](https://github.com/tricore-opentrix/opentrix/blob/main/docs/DEPLOYMENT.md) · [Phát hành](https://github.com/tricore-opentrix/opentrix/blob/main/docs/RELEASE.md) · [Giấy phép và nguồn mở](https://github.com/tricore-opentrix/opentrix/blob/main/docs/OPEN_SOURCE.md)
- [Quyết định kiến trúc (ADR)](https://github.com/tricore-opentrix/opentrix/blob/main/docs/08-decisions/README.md) · [Thuật ngữ](https://github.com/tricore-opentrix/opentrix/blob/main/GLOSSARY.md)
- [Đóng góp](https://github.com/tricore-opentrix/opentrix/blob/main/CONTRIBUTING.md) · [Quản trị dự án](https://github.com/tricore-opentrix/opentrix/blob/main/GOVERNANCE.md) · [Bảo mật](https://github.com/tricore-opentrix/opentrix/blob/main/SECURITY.md)

## Giấy phép

Mã nguồn OpenTrix phát hành theo [Apache License 2.0](https://github.com/tricore-opentrix/opentrix/blob/main/LICENSE), bản quyền 2026 TRICORE
contributors; xem [NOTICE](https://github.com/tricore-opentrix/opentrix/blob/main/NOTICE). Thư viện bên thứ ba, container image và dịch vụ đi kèm giữ
giấy phép riêng; xem [THIRD-PARTY-NOTICES.md](https://github.com/tricore-opentrix/opentrix/blob/main/THIRD-PARTY-NOTICES.md). Từng tệp mang thông tin
giấy phép theo chuẩn [REUSE](https://reuse.software/).
