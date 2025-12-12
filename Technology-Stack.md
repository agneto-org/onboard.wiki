# Technology Stack

Our development environment is built on the .NET ecosystem with supporting tools for testing, deployment, and project management.

## Stack Overview

| Category | Tools | Purpose |
|----------|-------|---------|
| **Development** | .NET 10, Visual Studio, VS Code | Core development platform |
| **Web Server** | IIS (Internet Information Services) | Application hosting |
| **API Testing** | Postman | REST API testing & documentation |
| **Version Control** | GitHub CLI, Co-signed commits | Source control & security |
| **CI/CD** | GitHub Actions | Automated deployment to IIS |
| **Testing** | Unit Testing, MOQ | Automated testing & mocking |
| **Authentication** | Okta | Identity management |
| **Document Processing** | Aspose | PDF, Excel, Word manipulation |
| **Project Management** | JIRA | Agile project tracking |
| **Notebooks** | Jupyter Notebooks (.NET) | Interactive documentation |
| **Utilities** | Notepad++, Node.js | Text editing & scripting |

## Tool Details

### Core Development

#### .NET 10
Our primary development framework. All backend services and APIs are built on .NET 10.

#### Visual Studio 2022
Primary IDE for .NET development. Required workloads:
- ASP.NET and web development
- .NET desktop development
- Data storage and processing

#### VS Code
Lightweight editor for quick edits, markdown documentation, and frontend work.

### Infrastructure

#### IIS (Internet Information Services)
Windows web server hosting our applications. Used for both local development and production deployments.

#### GitHub Actions
CI/CD pipeline automating builds, tests, and deployments to IIS servers.

### Testing & Quality

#### Unit Testing
We use xUnit/NUnit for unit testing. All new code requires test coverage.

#### MOQ
Mocking framework for isolating dependencies in unit tests.

#### Postman
API testing and documentation tool. Team collections are shared for consistent testing.

### Security

#### Okta
Identity provider handling authentication and authorization across our applications.

#### GPG Commit Signing
All commits must be cryptographically signed to verify author identity.

### Productivity

#### JIRA
Agile project management. All work is tracked through JIRA tickets.

#### Aspose
Document processing library for generating and manipulating PDFs, Excel files, and Word documents.

#### Jupyter Notebooks (.NET Interactive)
Interactive notebooks for documentation, prototyping, and data exploration using C#/F#.

---

**Next**: [[Installation Guide]] →
