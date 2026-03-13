# Technology Stack Evaluation
## Cemac Doors and Hardware - Building App
### Wrappr Technologies Pty Ltd via AIT

---

## Document Purpose

This document presents the formal evaluation of technology choices made for the Building App (app.building.com.au). For each technology category, it records the options considered, the evaluation criteria applied, the pros and cons assessed for each option, and the rationale for the technology selected. This evaluation was conducted as part of the R&D phase prior to commencing production development.

Technology selection decisions made at the beginning of a project have long-lived consequences. Selecting an inappropriate framework, database, or library can create technical debt that is extremely costly to address later. The investment in this evaluation was therefore justified by the risk-reduction it provided.

---

## 1. Server-Side Framework

### Options Considered

**Option A: Laravel (PHP)**
Laravel is a mature, full-featured PHP web framework with a large Australian developer community, comprehensive documentation, and strong built-in support for authentication, database abstraction, queuing, email, and session management.

**Option B: Django (Python)**
Django is a batteries-included Python web framework with strong convention-over-configuration principles. It is widely used in data-intensive applications and has a robust ORM.

**Option C: Express.js (Node.js)**
Express is a minimal, unopinionated JavaScript framework for Node.js. It provides maximum flexibility but requires manual selection and integration of all components (authentication, ORM, validation, etc.).

**Option D: Ruby on Rails**
Rails is a full-featured Ruby framework with strong convention-over-configuration principles. It has a mature ecosystem but a smaller Australian developer talent pool.

### Evaluation Criteria

| Criterion | Weight | Notes |
|-----------|--------|-------|
| Developer team expertise | High | Reduces learning curve and risk |
| Ecosystem maturity | High | Availability of required packages |
| Built-in feature set | Medium | Reduces integration overhead |
| Performance | Medium | Must meet NFR thresholds |
| Long-term support | High | Minimises future maintenance risk |
| Australian community support | Medium | Availability of local expertise |
| ORM capability | High | Complex queries required |

### Evaluation Results

| Criterion | Laravel | Django | Express.js | Rails |
|-----------|---------|--------|-----------|-------|
| Team expertise | High | Medium | High | Low |
| Ecosystem maturity | High | High | High | High |
| Built-in features | High | High | Low | High |
| Performance | High | High | Very High | Medium |
| Long-term support | High | High | Medium | High |
| Australian community | High | Medium | High | Low |
| ORM capability | High | High | Medium | High |
| **Overall** | **Strong** | **Good** | **Good** | **Weak** |

### Selected Technology: Laravel (PHP)

**Rationale:** Laravel was selected on the basis of the development team's established expertise, which materially reduced project risk. The comprehensive built-in feature set (Eloquent ORM, authentication scaffolding, queue system, email, session management, artisan CLI) meant that many foundational requirements could be met without third-party integration overhead. Laravel's Eloquent ORM was well suited to the complex relational queries required by the BOQ and DXD report generation engine. The large Australian PHP developer community provided confidence in the long-term availability of maintenance support. Performance benchmarking confirmed that Laravel's throughput was well within the requirements of the Building App at Cemac's user scale.

---

## 2. Database Technology

### Options Considered

**Option A: MySQL / MariaDB**
The most widely deployed open-source relational database. Well supported by Laravel's Eloquent ORM. Strong community and tooling ecosystem. Hosted versions available on all major cloud platforms.

**Option B: PostgreSQL**
A feature-rich open-source relational database with strong compliance to SQL standards, advanced indexing options, and superior support for complex queries and JSON storage.

**Option C: Microsoft SQL Server**
Enterprise-grade relational database. Strong features but significant licensing costs. Primarily relevant if the client had an existing SQL Server infrastructure.

**Option D: MongoDB (NoSQL)**
A document-oriented NoSQL database. Flexible schema design but lacking the relational integrity enforcement needed for a schedule management application.

**Option E: SQLite**
A file-based database suitable for development and very small deployments but unsuitable for a multi-user web application.

### Evaluation Criteria

| Criterion | Weight | Notes |
|-----------|--------|-------|
| Relational integrity enforcement | Critical | Door-hardware relationships require FK constraints |
| ORM compatibility | High | Must integrate cleanly with Laravel Eloquent |
| Performance at expected scale | High | Up to 500 doors, 60 hardware items per door |
| Transaction support | Critical | Bulk operations require full ACID transactions |
| Full-text search | Medium | Schedule search feature requirement |
| Indexing capabilities | High | Report queries require optimised indexes |
| Hosting availability | High | Must be available on target hosting platform |
| Cost | Medium | Open source preferred |

### Evaluation Results

| Criterion | MySQL | PostgreSQL | MSSQL | MongoDB |
|-----------|-------|-----------|-------|---------|
| Relational integrity | High | High | High | Low |
| ORM compatibility | High | High | Medium | Medium |
| Performance at scale | High | High | High | Medium |
| Transaction support | High | High | High | Medium (pre-v4) |
| Full-text search | Medium | High | High | Medium |
| Indexing capabilities | High | Very High | High | Medium |
| Hosting availability | High | High | Medium | High |
| Cost | Free | Free | High | Free |

### Selected Technology: MySQL

**Rationale:** MySQL was selected as the production database. Both MySQL and PostgreSQL met all critical requirements and either would have been an appropriate choice. MySQL was preferred because of the development team's greater operational familiarity with MySQL administration, query optimisation, and tuning in a production environment, which reduced the risk of performance issues that would only appear under real-world load. MySQL's compatibility with the target hosting platform was also well established. The potential advantages of PostgreSQL (advanced indexing types, superior JSON support) were not required by the specific feature set of the Building App.

---

## 3. Front-End Approach

### Options Considered

**Option A: Server-Side Rendered (SSR) with Blade Templates**
Laravel's native Blade templating engine renders HTML server-side. JavaScript enhances interactivity but the primary rendering is server-driven.

**Option B: Single-Page Application (SPA) with Vue.js**
Vue.js is a progressive JavaScript framework for building reactive single-page applications. All UI rendering happens client-side after an initial page load.

**Option C: Single-Page Application with React**
React is a JavaScript library for building component-based UIs. The most widely used front-end framework globally.

**Option D: Single-Page Application with Alpine.js (lightweight)**
Alpine.js provides reactive behaviour without a full SPA framework, suitable for applications that primarily use server-rendered HTML with selective interactivity.

### Evaluation Criteria

| Criterion | Weight | Notes |
|-----------|--------|-------|
| Interactive grid capability | Critical | Schedule grid requires real-time cell editing |
| Team expertise | High | Reduces learning curve and risk |
| Component ecosystem | High | Availability of grid, form, modal components |
| State management | High | Complex schedule state must be managed client-side |
| Performance | High | Grid must meet NFR thresholds |
| Bundle size | Medium | Initial load time must be acceptable |
| SEO requirements | Low | Application is behind authentication; SEO irrelevant |

### Evaluation Results

| Criterion | SSR Blade | Vue.js | React | Alpine.js |
|-----------|-----------|--------|-------|-----------|
| Interactive grid | Low | High | High | Low |
| Team expertise | High | High | Medium | Medium |
| Component ecosystem | Medium | High | Very High | Low |
| State management | Low | High | High | Low |
| Performance | Medium | High | High | Medium |
| Bundle size | Very Low | Medium | Medium | Very Low |

### Selected Technology: Vue.js

**Rationale:** The interactive schedule grid - which required real-time cell editing, virtual scrolling, drag-and-drop row reordering, and complex state management - made a full SPA approach necessary. Server-side rendering could not provide the interaction model required without an unacceptable amount of round-trip latency. Between Vue.js and React, Vue.js was selected based on the development team's expertise with the framework, which represented the primary risk-reduction factor. Vue.js's component ecosystem was mature and included grid components that could be extended for the virtual scrolling implementation validated in PoC 1.

---

## 4. Authentication Library and Approach

### Options Considered

**Option A: Laravel Sanctum**
Laravel's official lightweight authentication package, providing API token management and session-based authentication for SPAs.

**Option B: Laravel Passport**
Laravel's official OAuth2 server implementation, providing full OAuth2 authentication flows suitable for applications serving third-party API clients.

**Option C: JWT Authentication via Tymon/JWT-Auth**
A third-party package implementing JSON Web Token authentication, popular for stateless API authentication.

**Option D: Auth0 (third-party provider)**
A fully managed authentication platform providing login, registration, social login, MFA, and related services via API.

**Option E: AWS Cognito**
Amazon's managed authentication service, providing similar capabilities to Auth0 within the AWS ecosystem.

### Evaluation Criteria

| Criterion | Weight | Notes |
|-----------|--------|-------|
| Session invalidation on demand | Critical | Admin must be able to force-logout users |
| SPA compatibility | High | Must work with Vue.js front-end |
| Password reset flow | High | Email-based reset with time-limited tokens |
| Session timeout | High | Security requirement from Cemac |
| Implementation complexity | Medium | Simpler is preferred |
| External dependency | Medium | Prefer to minimise external dependencies |
| Cost | Medium | Ongoing cost should be minimal |

### Evaluation Results

Refer to EXP-014 and EXP-015 in the Technical Experiments Register for full evaluation data.

**JWT Authentication:** Session invalidation required maintaining a token blacklist (adding stateful complexity back into a nominally stateless system). Suitable for API-first architectures with third-party clients but over-engineered for this use case.

**Auth0 / Cognito:** Both capable but introduced ongoing per-user costs and external dependency. Features provided (social login, MFA, advanced threat detection) significantly exceeded requirements. Not justified at Cemac's scale.

**Laravel Passport:** OAuth2 complexity was not needed; no third-party client integration was required. Over-engineered for the use case.

### Selected Technology: Laravel Sanctum with Server-Side Sessions

**Rationale:** Laravel Sanctum with server-side sessions provided the cleanest implementation for a first-party SPA. Session invalidation on demand worked natively through the session store. Password reset was implemented using Laravel's built-in password reset functionality. Session timeout was configurable through standard session configuration. The approach required zero additional packages beyond Sanctum (which is a first-party Laravel package), minimised external dependencies, and was well documented.

---

## 5. Excel Processing Library

### Options Considered

Three PHP Excel processing libraries were evaluated (see EXP-007, EXP-008, EXP-009 in the Technical Experiments Register).

**Option A: PhpSpreadsheet**
The leading PHP library for reading and writing Excel files (.xlsx, .xls, .csv). Supports reading formula results, merged cells, cell formatting, and multiple worksheets. High feature coverage but higher memory usage for large files.

**Option B: Box/Spout**
A streaming-based PHP library designed for memory-efficient processing of large Excel files. Trades feature richness for performance.

**Option C: FastExcel (Laravel)**
A Laravel wrapper around Box/Spout providing a simplified API for common Excel operations within a Laravel application.

### Evaluation Results

| Criterion | PhpSpreadsheet | Box/Spout | FastExcel |
|-----------|---------------|-----------|-----------|
| Merged cell support | Full | Partial | Partial |
| Formula result reading | Yes | No | No |
| Memory efficiency | Medium | High | High |
| Feature richness | Very High | Medium | Medium |
| File format support | Very High | Medium | Medium |
| Test file pass rate | 14/15 | 9/15 | 9/15 |

### Selected Technology: PhpSpreadsheet with custom pre-processing normalisation layer

**Rationale:** PhpSpreadsheet was selected because Cemac's Excel templates included merged cells and formula-computed values that were essential to read correctly. Box/Spout and FastExcel could not handle these features. The memory overhead of PhpSpreadsheet was managed by processing files in segments and by setting PHP memory limits appropriately for the import endpoint. The custom normalisation pre-processor (developed during EXP-009 and RDA-014) addressed the edge cases that PhpSpreadsheet could not handle natively.

---

## 6. Report Generation Approach

### Options Considered

**Option A: Blade Template + dompdf**
Laravel Blade templates rendering HTML/CSS, converted to PDF using the dompdf PHP library.

**Option B: Blade Template + Wkhtmltopdf (headless browser)**
Blade templates rendered to PDF via Wkhtmltopdf, which uses a headless WebKit browser engine.

**Option C: TCPDF (programmatic PDF construction)**
Programmatic PDF generation using the TCPDF library, constructing documents element-by-element in PHP code.

**Option D: FPDF / FPDI (programmatic PDF)**
A lightweight programmatic PDF library. Less feature-rich than TCPDF but lower overhead.

### Evaluation Results

Refer to RDA-015, RDA-016, EXP-010, EXP-011, EXP-018, EXP-019 for full evaluation data.

| Criterion | Blade + dompdf | Blade + Wkhtmltopdf | TCPDF | FPDF |
|-----------|---------------|---------------------|-------|------|
| Generation time (500 doors) | 8-10s | 12-15s | 2.5-3.5s | 2-3s |
| Table page-break handling | Partial | Partial | Excellent | Good |
| Conditional sections | Good (template) | Good (template) | Good (code) | Good (code) |
| Header/footer | Good | Good | Excellent | Good |
| Template maintenance | 14 files | 14 files | Shared code | Shared code |
| CSS control (layout) | Good | Excellent | Programmatic | Programmatic |

### Selected Technology: TCPDF with shared programmatic report builder

**Rationale:** TCPDF was selected based on its excellent page-break handling, full header/footer support, and generation times well within the 5-second NFR threshold. The programmatic construction approach (as validated in PoC 3) enabled a shared rendering architecture across all 14 report variants, significantly reducing code duplication and maintenance burden compared to the 14-template approach required by Blade-based generation.

---

## 7. Email Service

### Options Considered

**Option A: Mailtrap (development only) + SMTP in production**
SMTP integration using a standard mail server or provider in production, with Mailtrap for testing.

**Option B: Mailgun**
A developer-oriented transactional email API service. Reliable delivery, good deliverability rates, generous free tier.

**Option C: SendGrid**
A widely used transactional email platform with strong deliverability and analytics.

**Option D: Amazon SES (Simple Email Service)**
AWS's email sending service. Very low cost per email but requires more configuration and is tied to the AWS ecosystem.

**Option E: Laravel native SMTP via hosting provider**
Using the hosting environment's built-in SMTP relay.

### Evaluation Criteria

| Criterion | Weight |
|-----------|--------|
| Deliverability | High |
| Ease of Laravel integration | High |
| Cost at Cemac's scale | Medium |
| Bounce/complaint handling | Medium |
| Transactional email features | Medium |

### Selected Technology: Mailgun

**Rationale:** Mailgun was selected for its excellent Laravel integration via the official Laravel Mailgun driver, strong deliverability for transactional email (password resets, notifications), simple API, and cost-effective pricing at Cemac's email volume. Mailgun's deliverability management features (bounce handling, complaint handling) reduced the risk of legitimate Cemac emails being flagged as spam.

---

## 8. Live Chat Widget

### Options Considered

**Option A: Intercom**
A comprehensive customer messaging platform with live chat, automated messages, and product tours. High feature set but significant ongoing cost.

**Option B: Crisp**
A modern live chat platform with a generous free tier, good UI, and simple integration.

**Option C: Tidio**
A live chat and chatbot platform with a free tier and easy web widget integration.

**Option D: Tawk.to**
A free live chat platform with no per-agent fees, simple JavaScript widget integration.

**Option E: Zendesk Chat**
Part of the Zendesk suite. Good features but tied to Zendesk ecosystem.

### Evaluation Criteria

| Criterion | Weight |
|-----------|--------|
| Cost | High |
| Ease of integration | High |
| Mobile support for agents | Medium |
| Customisation | Low |
| Reliability | High |

### Selected Technology: Tawk.to (with Crisp as fallback evaluation)

**Rationale:** Tawk.to was selected because it is entirely free (no per-agent fees), has a straightforward JavaScript widget integration that could be embedded in the Building App's layout, provides a mobile app for agents responding to chats, and has proven reliability at scale. Cemac's support volume does not justify the ongoing cost of Intercom or Zendesk Chat. Crisp was evaluated as an alternative with a good free tier, but Tawk.to's unlimited agent seats at no cost was the decisive factor.

---

## 9. Hosting and Cloud Platform

### Options Considered

**Option A: AWS (Amazon Web Services)**
Full cloud infrastructure from Amazon. Maximum flexibility but high operational complexity.

**Option B: DigitalOcean (Managed Droplet + Managed Database)**
Developer-friendly cloud hosting with managed droplets and managed database services. Simple pricing, good performance.

**Option C: Laravel Forge + DigitalOcean**
Laravel Forge is a server management tool that provisions and manages Laravel application servers on cloud providers including DigitalOcean. Provides automated deployment, SSL, queue workers, and scheduled tasks.

**Option D: Laravel Vapor (Serverless)**
AWS Lambda-based serverless hosting managed by the Laravel Vapor service. Auto-scaling but different architecture requirements.

**Option E: Shared Hosting (cPanel)**
Traditional shared web hosting. Low cost but inadequate for a production web application.

### Evaluation Criteria

| Criterion | Weight |
|-----------|--------|
| Laravel support | Critical |
| Performance | High |
| Cost at Cemac's scale | Medium |
| Managed database | High |
| SSL/HTTPS | High |
| Deployment automation | High |
| Operational simplicity | High |
| Backup and recovery | High |

### Selected Technology: Laravel Forge + DigitalOcean

**Rationale:** Laravel Forge provides a managed server provisioning and deployment platform specifically designed for Laravel applications, significantly reducing the operational overhead of deploying and maintaining a Laravel application. Combined with DigitalOcean's managed database service (for MySQL), this approach provided automated SSL certificate management, one-command deployments from Git, managed database backups, and queue worker management, without the complexity of full AWS infrastructure management. Cost was predictable and appropriate for Cemac's scale. DigitalOcean's Sydney region provided acceptable latency for Cemac's Stanmore-based users.

---

## 10. Version Control and Deployment Approach

### Options Considered

**Option A: GitHub with manual deployment**
Code hosted on GitHub. Deployments triggered manually via SSH or FTP.

**Option B: GitHub with Laravel Forge automated deployment**
Code hosted on GitHub. Laravel Forge configured to pull and deploy automatically on push to the main branch.

**Option C: GitHub with GitHub Actions CI/CD pipeline**
Code hosted on GitHub. GitHub Actions workflows run automated tests and deploy on successful test completion.

**Option D: Bitbucket with Bitbucket Pipelines**
Code hosted on Bitbucket with integrated CI/CD pipeline.

### Evaluation Criteria

| Criterion | Weight |
|-----------|--------|
| Team familiarity | High |
| Automated deployment | High |
| Test integration | Medium |
| Cost | Medium |
| Branch management | Medium |

### Selected Technology: GitHub with Laravel Forge automated deployment

**Rationale:** GitHub was the established version control platform for the development team. Laravel Forge's built-in GitHub integration provided automated deployment to the DigitalOcean server on push to the deployment branch, with zero additional configuration. This approach was adopted in preference to GitHub Actions CI/CD because the complexity of a full CI/CD pipeline with automated testing was not required at the project's current scale and testing maturity. The deployment pipeline could be enhanced with GitHub Actions in a future stage without changing the hosting or version control infrastructure.

**Branch Strategy:** The project used a standard Git Flow branch strategy - a main branch representing production, a develop branch for integration, and feature branches for individual features. Releases were made from the develop branch to main following QA sign-off.

---

## Summary of Technology Selections

| Category | Selected Technology | Primary Rationale |
|----------|--------------------|--------------------|
| Server-side framework | Laravel (PHP) | Team expertise; comprehensive built-in features |
| Database | MySQL | Team operational familiarity; platform compatibility |
| Front-end framework | Vue.js | Team expertise; SPA required for grid interactivity |
| Authentication | Laravel Sanctum + server-side sessions | Clean SPA integration; demand session invalidation |
| Excel processing | PhpSpreadsheet + custom pre-processor | Merged cell and formula support required |
| Report generation | TCPDF + programmatic builder | Performance; excellent page-break handling |
| Email service | Mailgun | Laravel integration; deliverability; cost |
| Live chat | Tawk.to | Cost-free; unlimited agents; reliable |
| Hosting | Laravel Forge + DigitalOcean | Laravel-optimised; managed DB; automated deploy |
| Version control | GitHub + Forge automated deployment | Team standard; integrated with hosting |

---

*This evaluation was conducted prior to production development and informed all subsequent architecture and implementation decisions. Technology choices were made on the basis of evidence from experiments and prototypes documented in the R&D Activity Log and Technical Experiments Register.*
