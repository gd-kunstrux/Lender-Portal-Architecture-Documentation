# Lender Portal - Architecture Overview

## System Purpose

The Lender Portal is a specialized web application for bank clients to manage construction loans that are associated with projects in the Kunstrux mobile application. It provides a FlutterFlow-based web interface for bank users to view loan data, process draw requests, communicate via chat, and send mobile app invitations to loan account holders.

## Core Components

### Frontend Layer
- **FlutterFlow Web Portal**: Low-code web interface for bank users
  - User authentication and session management
  - Dashboard views for construction loan portfolios
  - Construction draw request processing and approval workflows
  - Real-time chat/messaging interface with project stakeholders
  - Project information displays and progress tracking
  - Invitation management for loan account holders to download the mobile app

### Backend Services
- **C# .NET API Backend**: Core business logic and API orchestration
  - RESTful API endpoints serving the FlutterFlow frontend
  - JWT token validation and user session management
  - Business logic for loan processing and draw request workflows
  - Request/response transformation between different API protocols (REST to SOAP)
  - Integration orchestration between Kunstrux mobile backend and Jack Henry systems

### Data Layer
- **PostgreSQL Database**: Primary transactional data storage
  - User accounts, roles, and permissions
  - Portal-specific business data and configurations
  - Audit logs and compliance records
  - Session management and temporary data caching
  - Cached data from external systems for performance

## Technology Stack

### Frontend
- FlutterFlow (low-code platform)
- Responsive web design optimized for desktop usage
- Real-time updates for chat and status changes

### Backend
- C# with .NET Core/.NET 6+
- RESTful API design principles
- JWT authentication and authorization
- SOAP client libraries for Jack Henry integration

### Infrastructure
- AWS cloud hosting (same subscription as Kunstrux mobile backend)
- EC2 instances for primary compute
- AWS Lambda for serverless functions and event processing
- RDS PostgreSQL for database services
- CloudWatch for monitoring and logging
- API Gateway for external API management

## Security Considerations

- **Authentication**: JWT tokens for user sessions and external API calls
- **Authorization**: OAuth 2.0 for Jack Henry system integration
- **Data Protection**: TLS 1.3 encryption for all communications
- **Access Control**: Role-based access control (RBAC) for different bank user types
- **Audit Trail**: Comprehensive logging of all user actions and system integrations
- **Compliance**: Financial industry standards and data protection regulations

## Scalability

The system is designed to start small and scale with business growth:

- **Initial Scale**: Support for initial bank clients with moderate user load
- **Growth Planning**: Architecture supports horizontal scaling through EC2 auto-scaling groups
- **Performance**: Lambda functions for burst capacity and background processing
- **Database**: RDS PostgreSQL with read replicas for future high-traffic scenarios
- **Caching**: Database-level caching and application-level optimizations

## Integration Points

### Kunstrux Mobile Application Backend
- **Protocol**: REST API with JWT authentication
- **Data Access**: Project data, draw requests, chat/messaging
- **Operations**: Read operations for project/loan data, limited write operations for draw request updates
- **Authentication**: JWT token forwarding from portal user sessions

### Jack Henry jXchange
- **Protocol**: SOAP API with OAuth 2.0 authentication
- **Data Access**: Account information and customer data retrieval
- **Operations**: Read-only operations for initial launch
- **Authentication**: OAuth 2.0 client credentials flow

## Development Principles

- **API-First Design**: Backend services designed around API contracts
- **Microservices Thinking**: Modular architecture for future decomposition
- **Security by Design**: Security considerations integrated into all components
- **Observability**: Comprehensive logging, monitoring, and alerting
- **Infrastructure as Code**: AWS resources managed through code for consistency
- **Continuous Integration**: Automated testing and deployment pipelines

## Data Flow Summary

1. **User Access**: Bank user authenticates via FlutterFlow → JWT token issued
2. **Data Retrieval**: FlutterFlow → .NET Backend → Kunstrux REST API (project/loan data)
3. **Banking Data**: .NET Backend → Jack Henry SOAP API (account/customer info)
4. **Draw Processing**: FlutterFlow → .NET Backend → Kunstrux REST API (status updates)
5. **Communication**: Real-time chat data flows through Kunstrux backend
6. **Invitations**: Portal generates and sends mobile app invitation links

This architecture provides a robust foundation for the Lender Portal while maintaining clear separation between the web portal, mobile ecosystem, and banking systems.