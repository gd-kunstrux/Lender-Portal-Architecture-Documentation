# Lender Portal - Data Flow Diagrams

## Project Data Retrieval Flow

```mermaid
flowchart TD
    A[Bank User Logs into<br/>FlutterFlow Portal] --> B[FlutterFlow Validates<br/>JWT Token]
    B --> C{Token Valid?}

    C -->|No| D[Redirect to Login<br/>Page]

    C -->|Yes| E[FlutterFlow Requests<br/>Loan Portfolio Data]
    E --> F[.NET Backend Receives<br/>API Request]
    F --> G[Validate JWT Token<br/>Extract User Context]

    G --> H[.NET Backend Calls<br/>Kunstrux REST API]
    H --> I[JWT Token Forwarded<br/>in Authorization Header]
    I --> J[Kunstrux API Validates<br/>JWT Token]

    J --> K{Authentication<br/>Successful?}
    K -->|No| L[Return 401 Unauthorized<br/>to .NET Backend]

    K -->|Yes| M[Kunstrux Retrieves<br/>Project Data from DB]
    M --> N[Format Project/Loan Data<br/>as JSON Response]
    N --> O[Return Data to<br/>.NET Backend]

    O --> P[.NET Backend Processes<br/>Response Data]
    P --> Q[Optionally Cache Data<br/>in PostgreSQL]
    Q --> R[Transform Data for<br/>FlutterFlow Format]
    R --> S[Return Formatted Data<br/>to FlutterFlow]

    S --> T[FlutterFlow Renders<br/>Loan Portfolio Dashboard]

    L --> U[.NET Backend Returns<br/>Error to FlutterFlow]
    U --> V[FlutterFlow Shows<br/>Error Message]
```

## Draw Request Processing Flow

```mermaid
flowchart TD
    A[Bank User Reviews<br/>Draw Request in Portal] --> B[FlutterFlow Displays<br/>Draw Request Details]
    B --> C{User Action}

    C -->|Approve| D[FlutterFlow Sends<br/>Approval Request]
    C -->|Reject| E[FlutterFlow Sends<br/>Rejection Request]
    C -->|Request Info| F[FlutterFlow Sends<br/>Info Request]

    D --> G[.NET Backend Receives<br/>Approval Request]
    E --> G
    F --> G

    G --> H[Validate User Permissions<br/>for Draw Request]
    H --> I{Has Permission?}

    I -->|No| J[Return 403 Forbidden<br/>to FlutterFlow]

    I -->|Yes| K[.NET Backend Calls<br/>Kunstrux Draw API]
    K --> L[JWT Token Included<br/>in Request]
    L --> M[Kunstrux Validates<br/>Token & Permissions]

    M --> N{Valid Request?}
    N -->|No| O[Return Error Response<br/>to .NET Backend]

    N -->|Yes| P[Kunstrux Updates<br/>Draw Status in DB]
    P --> Q[Log Status Change<br/>in Audit Trail]
    Q --> R[Send Notifications<br/>to Project Stakeholders]

    R --> S[Return Success Response<br/>to .NET Backend]
    S --> T[.NET Backend Logs<br/>Action in PostgreSQL]
    T --> U[Return Confirmation<br/>to FlutterFlow]

    U --> V[FlutterFlow Updates UI<br/>Shows New Status]

    O --> W[.NET Backend Returns<br/>Error to FlutterFlow]
    W --> X[FlutterFlow Shows<br/>Error Message]

    J --> Y[FlutterFlow Shows<br/>Permission Denied]
```

## Bank Construction Loan Retrieval Flow

```mermaid
flowchart TD
    A[Bank User Requests<br/>Construction Loan Data] --> B[FlutterFlow Sends<br/>Loan Data Request]
    B --> C[.NET Backend Receives<br/>API Request]
    C --> D[Validate User Permissions<br/>for Bank Data Access]

    D --> E{Has Permission?}
    E -->|No| F[Return 403 Forbidden<br/>to FlutterFlow]

    E -->|Yes| G[.NET Backend Initiates<br/>Jack Henry API Call]
    G --> H[Retrieve OAuth Tokens<br/>from Secure Storage]
    H --> I[Request Access Token<br/>from Jack Henry OAuth]
    I --> J[Jack Henry Validates<br/>Client Credentials]

    J --> K{Authentication<br/>Successful?}
    K -->|No| L[Log Authentication Failure<br/>Return Error to FlutterFlow]

    K -->|Yes| M[Jack Henry Returns<br/>Access Token]
    M --> N[.NET Backend Stores<br/>Token Securely]
    N --> O[Construct SOAP Request<br/>for Loan Account Data]
    O --> P[Send SOAP Request<br/>to Jack Henry jXchange]

    P --> Q[Jack Henry Processes<br/>Request]
    Q --> R[Retrieve Loan Account<br/>Data from Banking Database]
    R --> S[Format Response as<br/>SOAP XML]
    S --> T[Return SOAP Response<br/>to .NET Backend]

    T --> U[.NET Backend Parses<br/>SOAP Response]
    U --> V[Transform XML to<br/>Internal Data Format]
    V --> W[Cache Data in<br/>PostgreSQL with TTL]
    W --> X[Format Data for<br/>FlutterFlow Display]
    X --> Y[Return Formatted Data<br/>to FlutterFlow]

    Y --> Z[FlutterFlow Renders<br/>Loan Account Information]

    L --> AA[.NET Backend Returns<br/>Error to FlutterFlow]
    AA --> BB[FlutterFlow Shows<br/>Error Message]

    F --> CC[FlutterFlow Shows<br/>Permission Denied]
```

## Real-Time Chat Flow

```mermaid
flowchart TD
    A[Bank User Sends<br/>Chat Message] --> B[FlutterFlow Captures<br/>Message Input]
    B --> C[FlutterFlow Sends Message<br/>to .NET Backend]
    C --> D[.NET Backend Validates<br/>User Permissions]

    D --> E[.NET Backend Calls<br/>Kunstrux Chat API]
    E --> F[JWT Token Included<br/>for Authentication]
    F --> G[Kunstrux Validates<br/>Token & User Access]

    G --> H{Access Valid?}
    H -->|No| I[Return Permission Error<br/>to .NET Backend]

    H -->|Yes| J[Kunstrux Stores Message<br/>in Chat Database]
    J --> K[Associate Message with<br/>Project & User Context]
    K --> L[Broadcast Message to<br/>Active Chat Participants]

    L --> M[Return Success Response<br/>to .NET Backend]
    M --> N[.NET Backend Logs<br/>Chat Activity]
    N --> O[Return Confirmation<br/>to FlutterFlow]

    O --> P[FlutterFlow Updates<br/>Chat Interface]

    I --> Q[.NET Backend Returns<br/>Error to FlutterFlow]
    Q --> R[FlutterFlow Shows<br/>Error in Chat]
```

## Invitation System Flow

```mermaid
flowchart TD
    A[Bank User Initiates<br/>Invitation Process] --> B[FlutterFlow Collects<br/>Recipient Information]
    B --> C[Validate Email/Phone<br/>Format & Requirements]
    C --> D{Valid Input?}

    D -->|No| E[Show Validation Errors<br/>to User]

    D -->|Yes| F[FlutterFlow Sends Invitation<br/>Request to .NET Backend]
    F --> G[.NET Backend Validates<br/>User Permissions]
    G --> H{Has Permission<br/>to Send Invitations?}

    H -->|No| I[Return 403 Forbidden<br/>to FlutterFlow]

    H -->|Yes| J[.NET Backend Generates<br/>Unique Invitation Token]
    J --> K[Store Token in PostgreSQL<br/>with Expiration & Context]
    K --> L[Generate Invitation Link<br/>with Token]
    L --> M[Send Invitation via<br/>Email/SMS Service]

    M --> N{Delivery<br/>Successful?}
    N -->|No| O[Log Delivery Failure<br/>Retry or Alert Admin]

    N -->|Yes| P[Log Invitation Sent<br/>in Audit Trail]
    P --> Q[Return Success Response<br/>to FlutterFlow]

    Q --> R[FlutterFlow Shows<br/>Invitation Sent Confirmation]

    I --> S[FlutterFlow Shows<br/>Permission Error]

    O --> T[Handle Failed Delivery<br/>Gracefully]
```

## Key Data Flow Principles

### Synchronous vs Asynchronous Processing

- **Synchronous**: User-facing operations (login, data retrieval, permission checks)
- **Asynchronous**: Background processing (notifications, data synchronization, audit logging)

### Error Handling Patterns

- **Authentication Errors (401/403)**: Clear error messages, redirect to login when needed
- **External API Failures**: Circuit breaker pattern, graceful degradation, retry logic
- **Validation Errors (400)**: Detailed field-level error messages for user correction
- **System Errors (500)**: Generic error messages, detailed logging for debugging

### Data Consistency Approaches

- **Strong Consistency**: User permission checks, financial data updates
- **Eventual Consistency**: Cached external data, chat message delivery
- **Transactional Integrity**: Draw request status changes, audit log entries

### Security Controls

- **Authentication**: JWT validation on every API call, token forwarding to external systems
- **Authorization**: Permission checks before sensitive operations, OAuth for system-to-system auth
- **Encryption**: TLS 1.3 for all communications, encrypted data at rest
- **Audit Trail**: Comprehensive logging of all user actions and data access
- **Input Validation**: Server-side validation of all external inputs, SQL injection prevention
