# 🔐 EvidenceVault — Digital Evidence Integrity & Management System

<p align="center">
  <img src="assets/evidencevault-banner.png" alt="EvidenceVault Banner" width="100%">
</p>

<p align="center">
  <strong>A Secure Digital Evidence Management & Integrity Verification Platform</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk" alt="Java">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.5.x-brightgreen?logo=springboot" alt="Spring Boot">
  <img src="https://img.shields.io/badge/MySQL-8%2B-blue?logo=mysql" alt="MySQL">
  <img src="https://img.shields.io/badge/Spring%20Security-Enabled-brightgreen?logo=springsecurity" alt="Spring Security">
  <img src="https://img.shields.io/badge/SHA--256-Integrity-blueviolet" alt="SHA-256">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License">
</p>

<p align="center">
  <strong>Secure • Tamper-Evident • Auditable • Role-Based</strong>
</p>

---

## 📌 Overview

**EvidenceVault** is a Java-based cybersecurity application developed using Spring Boot and MySQL for secure digital evidence management and integrity verification.

The application provides a centralized platform for investigators and administrators to register investigation cases, securely upload digital evidence, calculate SHA-256 cryptographic fingerprints, verify file integrity, detect potential tampering, maintain verification history, and generate downloadable evidence integrity reports.

EvidenceVault also implements a tamper-evident audit mechanism that connects application events through a chronological SHA-256 hash chain.

The primary objective is to improve the security, traceability, accountability, and integrity of digitally stored investigation evidence.

### 🎯 Key Objectives

- Securely manage digital investigation cases.
- Protect uploaded evidence against unauthorized access.
- Generate cryptographic SHA-256 fingerprints.
- Detect unauthorized modifications to stored evidence.
- Maintain verification history and audit records.
- Implement role-based access control.
- Provide downloadable evidence integrity reports.
- Improve application security through multiple defensive mechanisms.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| Secure Authentication | Spring Security-based authentication |
| Role-Based Access | ADMIN and INVESTIGATOR permissions |
| Case Management | Create and manage investigation cases |
| Secure Evidence Upload | File validation and protected storage |
| SHA-256 Fingerprinting | Cryptographic evidence fingerprints |
| Integrity Verification | Detect changes in uploaded evidence |
| Tampering Detection | Identify content modifications |
| Audit Trail | Chronological application activity records |
| Audit Integrity | SHA-256 hash-chain verification |
| Verification History | Historical verification results |
| Evidence Reports | Downloadable integrity reports |
| Account Protection | Login rate limiting and account lockout |
| Security Headers | CSP, HSTS and other security headers |
| Database Migrations | Version-controlled Flyway migrations |

---

## 🛠️ Technology Stack

### Backend

| Technology | Purpose |
|---|---|
| Java 17+ | Primary programming language |
| Spring Boot 3.5.x | Application framework |
| Spring MVC | Request handling and controllers |
| Thymeleaf | Server-side HTML rendering |
| Spring Data JPA | Database interaction |
| Hibernate | ORM implementation |
| Spring Security | Authentication and authorization |
| BCrypt | Password hashing |
| Flyway | Database schema migrations |
| Apache Tika | File content and MIME validation |
| ClamAV | Optional malware scanning |

### Database and Storage

| Technology | Purpose |
|---|---|
| MySQL 8+ | Relational database |
| UUID | Randomized evidence storage identifiers |
| SHA-256 | Evidence integrity fingerprints |
| Local File Storage | Physical evidence storage |

### Frontend

- HTML5
- CSS3
- Bootstrap 5
- JavaScript
- Thymeleaf templates
- Custom responsive styling

### Development and Testing

| Technology | Purpose |
|---|---|
| Apache Maven | Dependency management and build automation |
| JUnit 5 | Automated testing |
| Docker | Containerized deployment example |
| Nginx | Reverse proxy deployment example |
| Git | Version control |

---

## 🔐 Implemented Modules

EvidenceVault includes the following 28 functional and security modules.

### 1. Authentication and Access Control

- Secure login using Spring Security.
- ADMIN and INVESTIGATOR roles.
- BCrypt password hashing.
- Server-side authorization.
- Role-based page and operation restrictions.
- Admin-only user listing.

### 2. Investigation Case Management

- Register investigation cases.
- View and manage investigation records.
- Associate digital evidence with investigation cases.
- Restrict investigator access to their own cases.
- Allow administrators to access all cases.

### 3. Secure Evidence Upload

- Authenticated evidence uploads.
- File extension validation.
- MIME type validation.
- File magic-byte validation.
- Maximum file-size enforcement.
- Randomized UUID-based storage filenames.
- Atomic file creation using `CREATE_NEW`.

### 4. SHA-256 Evidence Fingerprinting

- Generate SHA-256 hashes during upload.
- Store the original calculated fingerprint.
- Recalculate hashes during verification.
- Compare calculated and stored fingerprints.

### 5. Evidence Integrity Verification

Three verification outcomes are supported:

| Status | Meaning |
|---|---|
| VERIFIED | Evidence content matches its original fingerprint |
| TAMPERED | Evidence content differs from its original fingerprint |
| VERIFICATION_FAILED | Verification could not be completed |

### 6. Verification History

- Maintain historical verification records.
- Store expected SHA-256 fingerprints.
- Store newly calculated fingerprints.
- Record verification timestamps.
- Maintain verification outcomes.

### 7. Tamper-Evident Audit Trail

- Record important application events.
- Track case and evidence operations.
- Record verification and download events.
- Maintain previous and current audit hashes.
- Connect audit records through a SHA-256 hash chain.

### 8. Audit Chain Integrity Verification

- Verify chronological audit records.
- Recalculate audit hashes.
- Validate previous-hash relationships.
- Detect modified or deleted audit events.
- Display audit integrity results.

### 9. Dashboard and Statistics

- Display evidence statistics.
- Show current integrity information.
- Present verification results.
- Provide an overview of investigation activity.

### 10. Evidence Download

- Authenticated evidence downloads.
- Case ownership authorization.
- Server-side access validation.
- Download activity recorded in the audit trail.

### 11. Downloadable Integrity Reports

- Generate plain-text evidence integrity reports.
- Include evidence identification details.
- Include SHA-256 fingerprints.
- Include verification information.
- Provide downloadable report output.

### 12. Login Security

- Login rate limiting.
- Account lockout.
- Authentication failure handling.
- Protection against repeated login attempts.

### 13. Web Application Security

- CSRF protection on browser forms.
- Content Security Policy (CSP).
- Frame-denial protection.
- Referrer Policy headers.
- Secure authentication and authorization.

### 14. Secure Physical Storage

- UUID-based physical filenames.
- Original filenames are not used as storage paths.
- Path traversal protection.
- Restricted evidence access.
- Configurable evidence storage directory.

### 15. Database Version Control

- Flyway database migrations.
- Version-controlled database schema.
- Repeatable application setup.
- Database migration validation.

### 16. Evidence Storage Abstraction

- Separate storage operations from business logic.
- Configurable storage location.
- Centralized evidence storage handling.

### 17. Atomic Evidence Creation

- Use `CREATE_NEW` when creating physical evidence files.
- Prevent accidental overwriting of existing storage files.
- Reduce file-creation race conditions.

### 18. Production Security Profile

- Production-specific application configuration.
- HTTP Strict Transport Security (HSTS).
- Secure cookie settings.
- Demo-user creation disabled in production.

### 19. Optional Malware Scanning

- Optional ClamAV integration.
- Malware scanning support for uploaded evidence.
- Additional protection before evidence is accepted.

### 20. Content Validation

- Apache Tika integration.
- MIME type inspection.
- File signature validation.
- Extension and content consistency checks.

### 21. Authorization and IDOR Protection

- Server-side ownership verification.
- Case-level access restrictions.
- Protection against cross-case evidence access.
- Prevent unauthorized access through manipulated record identifiers.

### 22. Archive and Recovery Considerations

- Evidence storage backup guidance.
- MySQL backup scripts.
- Recovery documentation.
- Deployment and recovery examples.

### 23. Deployment Support

- Docker deployment example.
- Nginx reverse proxy example.
- Optional ClamAV deployment example.
- Production configuration guidance.

### 24. Audit Event Coverage

Audit records cover important application activities, including:

- Case registration.
- Evidence operations.
- Integrity verification.
- Evidence downloads.
- Relevant security events.

### 25. Dashboard Audit Monitoring

- Audit-chain verification dashboard.
- Integrity status visibility.
- Detection of audit-chain inconsistencies.

### 26. Evidence Fingerprint Reporting

- Display evidence fingerprints.
- Show expected and calculated hashes.
- Maintain verification history.
- Generate downloadable integrity reports.

### 27. Automated Regression Testing

Automated tests cover:

- Authorization.
- Evidence upload security.
- Login security.
- Audit-chain integrity.
- Important application security behavior.

### 28. Production Deployment Guidance

- Environment-based configuration.
- Secure cookie configuration.
- HSTS guidance.
- Database backup and recovery.
- External malware scanning support.
- Recommendations for stronger audit immutability.

---

## 🏗️ Application Architecture

EvidenceVault follows a layered Spring Boot architecture.

```text
             USER / INVESTIGATOR
                      |
                      v
              THYMELEAF FRONTEND
                      |
                      v
                SPRING MVC
                      |
                      v
                 CONTROLLER
                      |
                      v
                  SERVICE
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       SECURITY    AUDIT       STORAGE
          |        SERVICE      SERVICE
          |           |           |
          +-----------+-----------+
                      |
                      v
                 REPOSITORY
                      |
                      v
                  HIBERNATE
                      |
                      v
                   MYSQL
```

### Architectural Components

| Layer | Responsibility |
|---|---|
| Controller | Handles HTTP requests |
| Service | Implements application business logic |
| Security | Authentication and authorization |
| Audit Service | Maintains audit events and integrity |
| Storage Service | Manages physical evidence files |
| Repository | Database operations |
| Hibernate/JPA | Object-relational mapping |
| MySQL | Persistent application data |
| Thymeleaf | Server-side user interface |

The application separates controllers, services, repositories, security components, entities, exception handling, and utility classes into dedicated packages.

---

## 🔒 Security Model

EvidenceVault implements multiple security controls to protect digital evidence and restrict unauthorized operations.

### 1. Evidence Storage Security

The application does not use the user-supplied original filename as the physical storage filename.

Instead, evidence is stored using UUID-based `.bin` filenames.

Example:

```text
Original filename:
server-log.txt

Physical storage filename:
550e8400-e29b-41d4-a716-446655440000.bin
```

This reduces filename-related security risks and prevents users from directly controlling physical storage paths.

### 2. SHA-256 Integrity Verification

During evidence upload:

1. The application validates the uploaded file.
2. The server calculates its SHA-256 fingerprint.
3. The evidence is stored using a randomized filename.
4. The calculated fingerprint is associated with the evidence record.

During verification:

1. The application retrieves the stored evidence.
2. The server recalculates its SHA-256 fingerprint.
3. The newly calculated fingerprint is compared with the original fingerprint.
4. The verification result is recorded.

Example:

```text
Original SHA-256:
a1b2c3d4...

Calculated SHA-256:
a1b2c3d4...

Result:
VERIFIED
```

If the file content changes, the calculated hash will normally differ from the original fingerprint, resulting in a TAMPERED status.

### 3. Role-Based Authorization

EvidenceVault supports two primary roles:

| Role | Permissions |
|---|---|
| ADMIN | Access to all investigation cases and administrative functionality |
| INVESTIGATOR | Access to investigation cases created by that investigator |

Authorization is enforced on the server side rather than relying only on frontend visibility.

This helps prevent unauthorized cross-case evidence access and IDOR vulnerabilities.

### 4. Tamper-Evident Audit Chain

Audit records are connected through SHA-256 hashes.

Each audit record maintains:

- `previous_hash`
- `integrity_hash`

Conceptual structure:

```text
Audit Event 1
     |
     v
Audit Event 2
     |
     v
Audit Event 3
     |
     v
Audit Event 4
```

Each record is linked to the preceding record through its hash relationship.

The application verifies the chain to identify inconsistencies caused by modified or deleted audit records.

**Important:** A hash chain is tamper-evident, not inherently tamper-proof. An attacker with sufficient database control may be able to rewrite the entire chain. External hash anchoring or immutable storage is recommended for higher-assurance deployments.

### 5. Additional Security Controls

- CSRF protection.
- Login rate limiting.
- Account lockout.
- BCrypt password hashing.
- Content and MIME validation.
- Path traversal protection.
- Secure cookies.
- Content Security Policy.
- HSTS in production.
- Authorization checks.
- Optional ClamAV scanning.

---

## 📁 Evidence Storage

Default physical storage directory:

```text
./storage/evidence
```

### Storage Configuration

| Property | Configuration |
|---|---|
| Default location | `./storage/evidence` |
| Maximum configured file size | 20 MB |
| Physical filename | UUID-based `.bin` |
| Integrity algorithm | SHA-256 |
| File validation | Extension, MIME and magic bytes |

### Allowed File Extensions

```text
pdf
txt
csv
jpg
jpeg
png
docx
zip
log
```

The application uses server-side validation rather than trusting the file extension or browser-provided content type alone.

---

## 🗄️ Database

EvidenceVault uses MySQL 8+ as its relational database.

Create the database:

```sql
CREATE DATABASE evidencevault;
```

Flyway manages database schema migrations.

The application uses Spring Data JPA and Hibernate for database interaction.

Database configuration can be supplied through environment variables.

```text
DB_URL
DB_USERNAME
DB_PASSWORD
```

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following:

- Java Development Kit 17 or later.
- Apache Maven.
- MySQL 8 or later.
- Git.

Verify installations:

```bash
java -version
mvn -version
mysql --version
```

### Step 1: Clone the Repository

```bash
git clone https://github.com/Infiniteim23/Evidance-vault.git
```

Navigate into the project:

```bash
cd Evidance-vault
```

### Step 2: Create the Database

Open MySQL:

```bash
mysql -u root -p
```

Create the database:

```sql
CREATE DATABASE evidencevault;
```

### Step 3: Configure Environment Variables

Configure the database credentials:

```bash
export DB_URL="jdbc:mysql://localhost:3306/evidencevault"
export DB_USERNAME="root"
export DB_PASSWORD="your_password"
```

Optionally configure the evidence storage directory:

```bash
export STORAGE_PATH="./storage/evidence"
```

On Windows PowerShell:

```powershell
$env:DB_URL="jdbc:mysql://localhost:3306/evidencevault"
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_password"
$env:STORAGE_PATH="./storage/evidence"
```

Make sure the variable names and configuration match the application's actual Spring Boot configuration.

### Step 4: Build and Test

Run:

```bash
mvn clean test
```

To package the application:

```bash
mvn clean package
```

### Step 5: Start the Application

Run:

```bash
mvn spring-boot:run
```

Alternatively, execute the packaged JAR:

```bash
java -jar target/*.jar
```

### Step 6: Open EvidenceVault

Navigate to:

```text
http://localhost:8080/login
```

---

## 👤 Demo Accounts

For local development, demo accounts can be seeded when demo-user creation is enabled.

| Role | Username | Password |
|---|---|---|
| ADMIN | `admin` | `Admin@123` |
| INVESTIGATOR | `investigator` | `Investigator@123` |

**Security Warning:** These are demonstration credentials only. Change them before sharing a deployment and never use default demo credentials in production.

For production:

```text
APP_SEED_ENABLED=false
```

The production profile disables demo-user creation and requires credentials to be supplied through environment variables or secure secrets.

---

## 🧪 Demonstration Workflow

The following workflow demonstrates the evidence integrity verification mechanism.

### Step 1: Login

Login using the INVESTIGATOR demo account.

### Step 2: Create an Investigation Case

Register a new investigation case from the dashboard.

### Step 3: Upload Evidence

Open the case and upload an allowed evidence file.

Example:

```text
server-log.txt
```

### Step 4: Generate SHA-256 Fingerprint

After upload, the application calculates the SHA-256 fingerprint on the server.

The generated fingerprint is associated with the evidence record.

### Step 5: Verify Evidence Integrity

Open the evidence record and select:

```text
Verify Integrity
```

Expected result:

```text
VERIFIED
```

### Step 6: Simulate Evidence Tampering

For a controlled local demonstration, modify the corresponding physical evidence file in the storage directory.

Do not perform this experiment on production evidence.

### Step 7: Verify Again

Run the integrity verification again.

Expected result:

```text
TAMPERED
```

### Step 8: Inspect Verification History

Open Verification History.

Review:

- Original expected SHA-256.
- Newly calculated SHA-256.
- Verification status.
- Verification timestamp.

### Step 9: Inspect Audit Trail

Open Audit Trail to review recorded application activities and integrity verification events.

### Step 10: Download the Integrity Report

Generate and download the evidence integrity report.

This demonstrates the application's evidence tracking and verification functionality.

---

## 🧪 Testing

EvidenceVault includes automated regression tests using JUnit 5.

The test coverage includes:

| Test Area | Purpose |
|---|---|
| Authorization Tests | Validate role and ownership restrictions |
| Upload Security Tests | Validate evidence upload protections |
| Login Security Tests | Validate login security controls |
| Audit Chain Tests | Validate audit hash-chain integrity |

Run the test suite:

```bash
mvn clean test
```

Build the application:

```bash
mvn clean package
```

---

## 🚀 Production Deployment

EvidenceVault includes production-oriented configuration and deployment examples.

Supported deployment components include:

- Docker.
- Nginx reverse proxy.
- MySQL.
- Optional ClamAV.
- Production Spring Boot profile.

### Production Security Configuration

The production profile provides:

- HSTS.
- Secure cookie settings.
- Demo-user creation disabled.
- Environment-based credential configuration.
- Database migration support.
- Login rate limiting.
- Account lockout.
- File content validation.
- Optional malware scanning.

### Production Recommendations

For a higher-assurance forensic deployment, consider implementing:

1. Immutable or WORM audit storage.
2. External audit hash anchoring.
3. Cryptographic signatures and secure key management.
4. Object-storage versioning.
5. Evidence retention policies.
6. Centralized security monitoring.
7. Forensic acquisition integrations.
8. Regular access reviews.
9. Encrypted backups.
10. Disaster recovery testing.

---

## ⚖️ Forensic and Legal Limitations

EvidenceVault provides technical mechanisms for evidence storage, fingerprinting, integrity verification, and auditability.

However, SHA-256 alone does not establish:

- Legal authenticity of evidence.
- Identity of the original file creator.
- Reliability of the original acquisition process.
- Completeness of the legal chain of custody.
- Absence of all possible tampering.

A SHA-256 match indicates that the compared file contents produce the same cryptographic fingerprint, subject to the security assumptions of the algorithm.

For actual forensic or legal use, additional controls such as documented acquisition procedures, trusted timestamps, cryptographic signatures, immutable storage, access controls, and validated operational processes are necessary.

EvidenceVault is an academic cybersecurity project and should not be treated as a certified forensic platform.

---

## 🎓 Project Information

**Project Name:** EvidenceVault

**Project Category:** Cybersecurity / Digital Forensics

**Application Type:** Web-Based Digital Evidence Management System

**Backend:** Java and Spring Boot

**Database:** MySQL

**Frontend:** Thymeleaf, Bootstrap 5, HTML, CSS and JavaScript

**Security:** Spring Security, BCrypt, SHA-256, CSRF Protection and Role-Based Authorization

**Purpose:** Secure digital evidence management, integrity verification, and tamper-evident audit tracking.

---

## 🔮 Future Enhancements

Potential future improvements include:

- Digital signatures for evidence authenticity.
- Trusted timestamping.
- External audit hash anchoring.
- Immutable evidence storage.
- Cloud object-storage integration.
- Advanced forensic acquisition workflows.
- Enhanced security monitoring.
- Multi-factor authentication integration.
- Advanced reporting and analytics.
- Evidence retention and lifecycle management.

---

## 📜 License

This project is distributed under the MIT License.

See the `LICENSE` file for more information.

---

## 🤝 Contributing

Contributions, suggestions, and security improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Run the automated tests.
5. Submit a pull request.

Please avoid submitting real investigation evidence, passwords, API keys, or sensitive information.

---

<p align="center">
  <strong>EvidenceVault — Protecting Digital Evidence Through Integrity, Security and Accountability.</strong>
</p>

<p align="center">
  Built with Java, Spring Boot and MySQL.
</p>
