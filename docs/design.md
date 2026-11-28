# System Design

## Architecture

The application uses a modular Flask Blueprint structure:

- `main`: entry routing
- `auth`: login and logout
- `cases`: student and staff case workflows
- `admin`: user lifecycle and audit view
- `models`: SQLAlchemy entities
- `audit`: shared audit logging
- `crypto`: application-layer field encryption

SQLite is appropriate for this prototype because it is serverless, portable and suitable for the limited assessment workload. It is not a substitute for external database hardening in a production multi-instance deployment.

The live application stores accounts, cases, notes, case history, and assignments in an operational SQLite database. Audit events are stored in a separate SQLite database configured with `AUDIT_DATABASE_URL`. A startup migration backs up an existing operational database, copies and verifies legacy audit rows, then removes the legacy audit table. Test databases are in-memory; synthetic workflow evidence uses a separate database.

The audit store keeps actor IDs without a cross-database foreign key; the administrator view resolves those IDs against the operational account store. SQLite cannot make writes across two database files atomic, and both files remain accessible to the application process. File separation supports independent storage and backup controls but is not, by itself, a strong security boundary or tamper-proof audit service.

## Core entities

- User: credentials, role, first name, surname, optional phone number, course, study level and active status
- SupportCase: student, category, encrypted description, status and current assignee
- CaseNote: individually encrypted, append-only internal staff notes
- CaseHistory: status changes and non-sensitive case activity summaries
- CaseAssignment: assignment and unassignment history, separate from the current assignee
- AuditLog: actor, action, target, details, IP address and timestamp

## Access model

- Student: create and view only their own cases; edit or withdraw a request only while it is new and unassigned
- Staff: search/filter assigned or unassigned active cases, claim an unassigned case, and update cases assigned to them
- Administrator: search/filter all cases and users, manage roles, assignments and case oversight; self-role changes are denied
- Public navigation: role-specific sign-in portals improve clarity, while the submitted portal selection is checked against the stored account role and does not grant privileges

Staff-only notes are hidden from students by route and template logic. Each note is retained as a separate encrypted record instead of replacing prior notes. Case history presents only a restricted, non-sensitive summary to students. Assignment history records both assigning and unassigning actions while `SupportCase.assigned_to_id` remains the current assignment. Withdrawals preserve the case and audit record rather than deleting data. Server-side role checks remain the primary control.

## Data-flow diagram and trust boundaries

The browser is untrusted. The Flask application validates and authorizes requests before accessing SQLite. In a deployed environment, HTTPS is provided by the deployment's reverse proxy; local development does not itself provide HTTPS.

```mermaid
flowchart LR
    subgraph TB1["TB-1: Browser / external user"]
        actor["Student, staff, or administrator"]
    end

    subgraph TB2["TB-2: Flask application"]
        routes["Routes and forms"]
        checks["Authentication, CSRF, role and case-ownership checks"]
        workflow["Case and account workflows"]
        protectedFields["SQLAlchemy password-hash and encrypted-text handling"]
        audit["Audit and case-history recording"]
    end

    subgraph TB3["TB-3: Operational data store"]
        operational[("Operational SQLite database<br/>profiles, password hashes, workflow data,<br/>encrypted case descriptions and staff notes")]
    end

    subgraph TB4["TB-4: Audit data store"]
        auditdb[("Separate SQLite audit database<br/>actor IDs, actions, targets and timestamps")]
    end

    subgraph TB5["TB-5: Protected server configuration"]
        keys["SECRET_KEY and ENCRYPTION_KEY<br/>provided through environment configuration"]
    end

    actor -->|"Credentials and case requests<br/>(HTTPS when deployed)"| routes
    routes --> checks
    checks --> workflow
    workflow --> protectedFields
    protectedFields -->|"Authorized reads and writes"| operational
    workflow --> audit
    audit --> auditdb
    keys -.->|"Session signing and field encryption"| checks
    keys -.->|"Field encryption and decryption"| protectedFields
```

## UML class diagram

The diagram shows the persistent entities and their principal relationships. Optional user relationships represent records that can have no author, such as a system-generated case note or an unassignment event. The audit actor relationship is resolved by ID in application code because the audit store has no cross-database foreign key.

```mermaid
classDiagram
    class User {
        int id
        string username
        string role
        string student_id
        string course
        string password_hash
    }

    class SupportCase {
        int id
        int student_id
        string category
        EncryptedText description
        string status
        int assigned_to_id
        datetime submission_date
        datetime last_updated
    }

    class CaseNote {
        int id
        int case_id
        int author_id
        EncryptedText note
        datetime created_at
    }

    class CaseHistory {
        int id
        int case_id
        int updated_by_id
        string previous_status
        string new_status
        string update_description
        datetime updated_at
    }

    class CaseAssignment {
        int id
        int case_id
        int staff_id
        int assigned_by_id
        string action
        datetime assigned_at
    }

    class AuditLog {
        int id
        int actor_id
        string action
        string target_type
        int target_id
        datetime created_at
    }

    User "1" --> "0..*" SupportCase : submits
    User "0..1" --> "0..*" SupportCase : assigned staff
    SupportCase "1" --> "0..*" CaseNote : has
    User "0..1" --> "0..*" CaseNote : authors
    SupportCase "1" --> "0..*" CaseHistory : has
    User "0..1" --> "0..*" CaseHistory : updates
    SupportCase "1" --> "0..*" CaseAssignment : records
    User "0..1" --> "0..*" CaseAssignment : assigned staff
    User "0..1" --> "0..*" CaseAssignment : assigned by
    User "0..1" --> "0..*" AuditLog : acts
```

## Secure design decisions

- Passwords use Werkzeug scrypt hashes.
- CSRF tokens protect POST actions.
- Case text and staff notes use encrypted SQLAlchemy fields.
- Searches intentionally exclude encrypted request descriptions and internal notes; they use case IDs, categories, student profile fields, statuses and dates instead.
- The session lifetime is 30 minutes.
- SQLite foreign keys and unique constraints protect core data relationships.
- SQLite foreign-key enforcement is enabled for every application connection. A versioned startup migration upgrades existing SQLite files and creates a timestamped backup before changing a legacy schema.
- User names are stored as first name and surname; a compatibility `full_name` property preserves existing display, search and account-seeding call sites.
- Audit entries support accountability in a separate database and do not store passwords or free-text secrets. Actor IDs are resolved in the operational database at display time.
- Login and registration requests are rate limited by client IP, and request bodies are capped at 1 MiB. The default in-memory limit store is suitable for local development only.
- Errors use generic authentication responses to avoid account enumeration.

## Limitations

- No production identity provider or MFA
- In-memory rate-limit state is per process and resets on restart; production multi-worker deployments need shared storage or equivalent reverse-proxy controls.
- Audit writes and operational-data writes span two SQLite files and are not atomic; a production system requiring transactional audit guarantees should use a shared database transaction or an outbox design.
- No database backup automation
- No encrypted transport locally unless HTTPS is placed in front of the process
