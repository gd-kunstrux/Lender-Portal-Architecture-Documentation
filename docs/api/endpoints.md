# API Endpoints Documentation

## Overview

This document outlines the REST API endpoints for the Lender Portal system. All endpoints follow RESTful conventions and use JSON for request/response bodies.

## Base URL
```
https://api.lenderportal.com/v1
```

## Authentication

All API requests require authentication using JWT tokens in the Authorization header:

```
Authorization: Bearer <jwt_token>
```

## Common Response Formats

### Success Response
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation completed successfully"
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input parameters",
    "details": { ... }
  }
}
```

## Endpoints

### Authentication

#### POST /auth/login
Authenticate user and return JWT token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "role": "borrower"
    }
  }
}
```

#### POST /auth/refresh
Refresh JWT token.

**Response:**
```json
{
  "success": true,
  "data": {
    "token": "new_jwt_token_here"
  }
}
```

### Loan Applications

#### GET /applications
Get user's loan applications.

**Query Parameters:**
- `status` (optional): Filter by status (draft, submitted, under_review, approved, denied)
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)

**Response:**
```json
{
  "success": true,
  "data": {
    "applications": [
      {
        "id": "app_123",
        "status": "under_review",
        "loanAmount": 25000,
        "loanType": "personal",
        "createdAt": "2024-01-15T10:30:00Z",
        "updatedAt": "2024-01-16T14:20:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 1,
      "totalPages": 1
    }
  }
}
```

#### POST /applications
Create new loan application.

**Request Body:**
```json
{
  "loanType": "personal",
  "loanAmount": 25000,
  "loanTerm": 36,
  "purpose": "Debt consolidation",
  "personalInfo": {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "phone": "+1234567890",
    "ssn": "123-45-6789",
    "address": {
      "street": "123 Main St",
      "city": "Anytown",
      "state": "CA",
      "zipCode": "12345"
    }
  },
  "financialInfo": {
    "annualIncome": 75000,
    "employmentStatus": "employed",
    "employer": "Tech Corp",
    "creditScore": 720
  }
}
```

#### GET /applications/{id}
Get specific loan application details.

**Response:**
```json
{
  "success": true,
  "data": {
    "application": {
      "id": "app_123",
      "status": "under_review",
      "loanAmount": 25000,
      "loanType": "personal",
      "createdAt": "2024-01-15T10:30:00Z",
      "documents": [
        {
          "id": "doc_456",
          "type": "paystub",
          "status": "approved",
          "uploadedAt": "2024-01-15T11:00:00Z"
        }
      ],
      "comments": [
        {
          "id": "comment_789",
          "author": "Loan Officer",
          "message": "Please provide additional documentation",
          "createdAt": "2024-01-16T09:15:00Z"
        }
      ]
    }
  }
}
```

#### PUT /applications/{id}
Update loan application.

**Request Body:** (same structure as POST, partial updates allowed)

#### POST /applications/{id}/submit
Submit loan application for review.

### Documents

#### POST /applications/{id}/documents
Upload document for loan application.

**Content-Type:** `multipart/form-data`

**Form Data:**
- `file`: The document file
- `type`: Document type (paystub, bank_statement, tax_return, etc.)

**Response:**
```json
{
  "success": true,
  "data": {
    "document": {
      "id": "doc_456",
      "type": "paystub",
      "status": "processing",
      "uploadedAt": "2024-01-15T11:00:00Z"
    }
  }
}
```

#### GET /documents/{id}/download
Download document file.

**Response:** Binary file data

### Admin Endpoints (Loan Officers)

#### GET /admin/applications
Get all loan applications for review (admin only).

**Query Parameters:**
- `status`: Filter by status
- `assignedTo`: Filter by assigned officer
- `dateFrom`: Filter by date range
- `dateTo`: Filter by date range

#### PUT /admin/applications/{id}/assign
Assign application to loan officer.

**Request Body:**
```json
{
  "officerId": "officer_123"
}
```

#### PUT /admin/applications/{id}/decision
Make approval/denial decision.

**Request Body:**
```json
{
  "decision": "approved", // or "denied"
  "comments": "Application meets all requirements",
  "approvedAmount": 25000,
  "approvedTerm": 36,
  "interestRate": 8.5
}
```

## Error Codes

| Code | Description |
|------|-------------|
| `VALIDATION_ERROR` | Invalid input parameters |
| `AUTHENTICATION_ERROR` | Invalid or missing authentication |
| `AUTHORIZATION_ERROR` | Insufficient permissions |
| `NOT_FOUND_ERROR` | Resource not found |
| `RATE_LIMIT_ERROR` | Too many requests |
| `INTERNAL_ERROR` | Internal server error |

## Rate Limits

- **Authenticated requests**: 1000 requests per hour
- **File uploads**: 50 uploads per hour, 10MB max file size
- **Admin endpoints**: 2000 requests per hour

## Versioning

API versioning is handled through the URL path (`/v1/`). Breaking changes will result in new versions.