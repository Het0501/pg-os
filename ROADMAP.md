# PG OS — Project Roadmap

> The development roadmap for PG OS, an open-source Property & PG Operations Management System.

This roadmap communicates the current state of PG OS, its development priorities, and the direction of future contributions.

**Important:** PG OS is currently a working product/UI/workflow prototype. Features marked as implemented describe prototype functionality, not necessarily production-ready backend functionality.

---

## 1. Current Status

**Stage:** Working product prototype

The project currently demonstrates a centralized PG operations experience, including property management, tenants, rent, expenses, maintenance, vacancies, leads, onboarding, public listings, and reporting.

The application primarily uses frontend logic and local prototype state. A persistent production backend is not yet complete.

---

## 2. Prototype Foundation — Implemented

The following functionality is represented in the current prototype.

### Core Operations
- [x] Property management interface
- [x] Room and bed management
- [x] Bed availability and assignment workflows
- [x] Tenant management
- [x] Rent and payment tracking interface
- [x] Expense management interface
- [x] Maintenance tracking interface
- [x] Vacancy management

### Business Workflows
- [x] Lead CRM interface
- [x] Tenant onboarding workflow
- [x] Bed assignment and tenant admission workflow
- [x] Public property listings
- [x] Website enquiry to CRM workflow
- [x] Vacancy-aware listing workflows

### Dashboard and Experience
- [x] Operational dashboard
- [x] Financial charts and reporting interfaces
- [x] Global search
- [x] Notification interface
- [x] Demo role-aware navigation
- [x] Responsive layouts
- [x] Shared UI components and design system

---

## 3. Current Development Priorities

These are areas for improving the existing prototype before expanding into a production platform.

### Reliability and Quality
- [ ] Review existing operational workflows
- [ ] Identify and fix functional inconsistencies
- [ ] Improve form validation
- [ ] Improve error and empty states
- [ ] Review data consistency between connected modules
- [ ] Improve accessibility
- [ ] Expand automated testing
- [ ] Verify production builds regularly

### Developer Experience
- [ ] Standardize development conventions
- [ ] Review dependency and package-manager consistency
- [ ] Improve project architecture documentation
- [ ] Establish clear contribution boundaries
- [ ] Introduce automated code-quality checks

---

## 4. Production Backend — Planned

The transition from a frontend prototype to a persistent application.

### Backend and API
- [ ] Design backend architecture
- [ ] Establish API structure
- [ ] Implement server-side business logic
- [ ] Implement server-side validation
- [ ] Introduce centralized error handling
- [ ] Implement persistent data storage

### Database
- [ ] Design PostgreSQL schema
- [ ] Establish entity relationships
- [ ] Implement database migrations
- [ ] Implement transactional operations
- [ ] Establish backup and recovery procedures

### Authentication and Authorization
- [ ] Implement secure authentication
- [ ] Implement session management
- [ ] Introduce production role-based access control
- [ ] Implement server-side authorization
- [ ] Add account and password management

---

## 5. Business Operations — Planned

### Payments and Financial Operations
- [ ] Integrate payment gateway
- [ ] Support online rent payments
- [ ] Implement payment reconciliation
- [ ] Generate payment receipts
- [ ] Implement automated rent reminders
- [ ] Improve financial reporting

### Operational Automation
- [ ] Automated notifications
- [ ] Configurable operational reminders
- [ ] Improved maintenance workflows
- [ ] Enhanced tenant lifecycle management
- [ ] Improved lead-to-admission workflows

---

## 6. Security and Infrastructure — Planned

### Application Security
- [ ] Input validation and sanitization
- [ ] Rate limiting
- [ ] Secure session handling
- [ ] Authorization testing
- [ ] Audit logging
- [ ] Secret management
- [ ] Security review

### Infrastructure and Deployment
- [ ] Production deployment architecture
- [ ] CI/CD pipeline
- [ ] Automated build validation
- [ ] Error tracking
- [ ] Application monitoring
- [ ] Database backups
- [ ] Recovery procedures

---

## 7. Long-Term Direction

Potential future improvements:

- Multi-property and multi-operator management
- Advanced financial intelligence
- Better operational analytics
- Mobile application
- Document management
- Advanced reporting
- AI-assisted operational workflows

These are longer-term possibilities, not commitments to immediate implementation.

---

## 8. How to Contribute

Contributors are welcome to help improve PG OS.

Potential contribution areas:

| Area | Opportunities |
|---|---|
| Frontend | UI improvements, responsive design |
| Backend | API development, business logic |
| Database | PostgreSQL schema and migrations |
| Security | Authentication and authorization |
| Payments | Payment integrations |
| Testing | Unit and integration tests |
| Infrastructure | CI/CD and deployment |
| Documentation | Developer guides and technical documentation |

Before starting significant work:

1. Check existing GitHub issues.
2. Discuss substantial changes before implementation.
3. Follow the repository's CONTRIBUTING.md.
4. Submit changes through a pull request.

---

## 9. Roadmap Principles

- Prioritize reliable functionality over feature quantity.
- Preserve existing working workflows.
- Avoid presenting prototype functionality as production-ready.
- Maintain clear architecture and documentation.
- Prioritize security and data integrity.
- Welcome practical, well-scoped community contributions.

---

## 10. Roadmap Updates

This roadmap is a living document and will evolve as PG OS develops.

Features and priorities may change based on technical feasibility, contributor feedback, and real-world product requirements.

There are currently no fixed delivery dates associated with these roadmap items.

---

**PG OS — One system for running the entire PG operation.**
