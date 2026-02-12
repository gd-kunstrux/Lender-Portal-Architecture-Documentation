# Data Flow Diagrams

## Loan Application Data Flow

```mermaid
flowchart TD
    A[Borrower Starts Application] --> B[Web App Collects<br/>Basic Information]
    B --> C[Application Service<br/>Validates Data]
    C --> D{Data Valid?}

    D -->|No| E[Return Validation Errors<br/>to Borrower]
    E --> B

    D -->|Yes| F[Store Application Draft<br/>in Database]
    F --> G[Generate Application ID]
    G --> H[Send Confirmation Email<br/>to Borrower]

    H --> I[Borrower Uploads<br/>Required Documents]
    I --> J[Document Service<br/>Processes Files]
    J --> K[OCR Text Extraction<br/>from Documents]
    K --> L[Store Documents in S3<br/>with Metadata]

    L --> M[Borrower Completes<br/>Application Submission]
    M --> N[Application Service<br/>Moves to Under Review]
    N --> O[Notify Loan Officer<br/>via Email/Dashboard]

    O --> P[Loan Officer Reviews<br/>Application & Documents]
    P --> Q{Decision}

    Q -->|Request More Info| R[Send Request to Borrower<br/>for Additional Documents]
    R --> I

    Q -->|Approve| S[Application Service<br/>Updates Status to Approved]
    S --> T[Generate Loan Agreement<br/>and Terms]

    Q -->|Deny| U[Application Service<br/>Updates Status to Denied]
    U --> V[Send Denial Notification<br/>to Borrower]

    T --> W[Send Loan Agreement<br/>to Borrower for Signature]
    W --> X[Borrower Reviews<br/>and Signs Agreement]
    X --> Y[Document Service<br/>Verifies Digital Signature]
    Y --> Z[Application Service<br/>Finalizes Loan]
    Z --> AA[Integration Service<br/>Initiates Funding Process]
    AA --> BB[Bank Processes<br/>Fund Disbursement]
    BB --> CC[Send Funding Confirmation<br/>to Borrower & Officer]
```

## Authentication Data Flow

```mermaid
flowchart TD
    A[User Attempts Login] --> B[Web App Sends<br/>Credentials to API Gateway]
    B --> C[Authentication Service<br/>Receives Request]

    C --> D{User Exists<br/>in Database?}
    D -->|No| E[Return Invalid<br/>Credentials Error]

    D -->|Yes| F[Verify Password<br/>Hash]
    F --> G{Password<br/>Valid?}

    G -->|No| E

    G -->|Yes| H[Generate JWT Token<br/>with User Claims]
    H --> I[Store Session in Redis<br/>Cache]
    I --> J[Return JWT Token<br/>to Client]

    J --> K[Client Stores Token<br/>in Local Storage]
    K --> L[Subsequent API Calls<br/>Include JWT in Header]

    L --> M[API Gateway Validates<br/>JWT Token]
    M --> N{Token Valid<br/>and Not Expired?}

    N -->|No| O[Return 401 Unauthorized<br/>Force Re-login]

    N -->|Yes| P[Extract User Permissions<br/>from Token Claims]
    P --> Q[Allow API Request<br/>to Proceed]
```

## Document Processing Data Flow

```mermaid
flowchart TD
    A[Borrower Uploads<br/>Document File] --> B[Web App Validates<br/>File Type & Size]
    B --> C{Valid File?}

    C -->|No| D[Return Error:<br/>Invalid File Type/Size]

    C -->|Yes| E[Web App Sends File<br/>to Document Service]
    E --> F[Document Service<br/>Generates Unique ID]
    F --> G[Store File Temporarily<br/>for Processing]

    G --> H[Scan for Viruses<br/>using Antivirus Service]
    H --> I{Scan Passed?}

    I -->|No| J[Quarantine File<br/>Send Alert to Admin]

    I -->|Yes| K[Extract Metadata:<br/>File Name, Size, Type]
    K --> L[Perform OCR<br/>Text Extraction]
    L --> M[Store Extracted Text<br/>in Database]

    M --> N[Upload Original File<br/>to AWS S3]
    N --> O[Generate Secure<br/>Download URL]
    O --> P[Store File Metadata<br/>in Database with S3 URL]

    P --> Q[Link Document to<br/>Loan Application]
    Q --> R[Return Success Response<br/>to Web App]

    R --> S[Web App Updates UI<br/>to Show Document Status]
```

## Key Data Flow Principles

### Synchronous vs Asynchronous Processing

- **Synchronous**: User-facing operations (login, form validation, basic CRUD)
- **Asynchronous**: Background processing (OCR, credit checks, notifications, file processing)

### Error Handling

- **Client Errors (4xx)**: Validation errors, authentication failures
- **Server Errors (5xx)**: System failures, database connection issues
- **Retry Logic**: Automatic retries for transient failures (network timeouts, service unavailable)

### Data Consistency

- **ACID Transactions**: Critical financial operations (loan approval, fund disbursement)
- **Eventual Consistency**: Non-critical operations (notifications, audit logging)
- **Saga Pattern**: Complex multi-step operations with compensation logic

### Security Controls

- **Input Validation**: All user inputs validated on client and server
- **Encryption**: Sensitive data encrypted at rest and in transit
- **Audit Trail**: All data changes logged with user context and timestamp
- **Data Masking**: PII data masked in logs and non-production environments