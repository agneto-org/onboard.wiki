# Learning Plan

A structured 4-week program to get you productive with our technology stack.

## Week 1: Environment Setup & Fundamentals

**Goal**: Complete workstation setup and understand core development tools.

### Tasks

- [ ] Install all required software (see [[Installation Guide]])
- [ ] Configure Visual Studio with .NET 10 workloads
- [ ] Set up GitHub CLI and configure commit signing (GPG keys)
- [ ] Clone the team repository and build locally
- [ ] Complete JIRA onboarding and familiarize with project boards
- [ ] Review project documentation (README files, wikis)

### Success Criteria

By end of Week 1, you should be able to:
- Build and run the project locally
- Create a signed commit
- Navigate JIRA and find your assigned tickets

---

## Week 2: Testing & API Development

**Goal**: Master testing fundamentals and API workflows.

### Tasks

- [ ] Complete Unit Testing tutorial with xUnit/NUnit
- [ ] Learn MOQ for mocking dependencies
- [ ] Set up Postman collections for existing APIs
- [ ] Write your first unit tests for a component
- [ ] Learn Markdown documentation standards
- [ ] Create your first pull request with proper documentation

### Key Concepts

```csharp
// Example: Basic unit test with MOQ
[Fact]
public void GetUser_ReturnsUser_WhenUserExists()
{
    // Arrange
    var mockRepo = new Mock<IUserRepository>();
    mockRepo.Setup(r => r.GetById(1)).Returns(new User { Id = 1, Name = "Test" });
    var service = new UserService(mockRepo.Object);
    
    // Act
    var result = service.GetUser(1);
    
    // Assert
    Assert.NotNull(result);
    Assert.Equal("Test", result.Name);
}
```

### Success Criteria

By end of Week 2, you should be able to:
- Write unit tests with mocked dependencies
- Test APIs using Postman
- Submit a well-documented PR

---

## Week 3: Authentication & Deployment

**Goal**: Understand security practices and CI/CD pipeline.

### Tasks

- [ ] Complete Okta integration tutorial
- [ ] Understand OAuth 2.0 and OpenID Connect flows
- [ ] Study GitHub Actions workflows for IIS deployment
- [ ] Configure local IIS for development testing
- [ ] Deploy a test application to local IIS
- [ ] Review release notes process and templates

### Key Concepts

**OAuth 2.0 Flow (Simplified)**
```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  User    │────▶│   App    │────▶│  Okta    │
└──────────┘     └──────────┘     └──────────┘
                      │                 │
                      │◀────Token───────┤
                      │                 │
                      ▼                 │
                 ┌──────────┐          │
                 │   API    │◀─Verify──┘
                 └──────────┘
```

### Success Criteria

By end of Week 3, you should be able to:
- Explain how Okta authentication works in our apps
- Deploy an application to local IIS
- Understand the GitHub Actions deployment workflow

---

## Week 4: Advanced Tools & Integration

**Goal**: Become proficient with specialized tools.

### Tasks

- [ ] Complete Aspose tutorial for document processing
- [ ] Set up .NET Interactive (Jupyter Notebooks)
- [ ] Create interactive documentation for a module
- [ ] Complete a feature task from JIRA (with code review)
- [ ] Write release notes for your changes
- [ ] Knowledge transfer session with mentor

### Example: Aspose PDF Generation

```csharp
using Aspose.Pdf;

var document = new Document();
var page = document.Pages.Add();
page.Paragraphs.Add(new TextFragment("Hello, World!"));
document.Save("output.pdf");
```

### Success Criteria

By end of Week 4, you should be able to:
- Generate documents using Aspose
- Create interactive notebooks for documentation
- Complete a full development cycle (ticket → code → PR → deploy)

---

## Post-Onboarding

After completing the 4-week program:

1. **Schedule knowledge transfer** with your mentor to discuss learnings
2. **Identify areas** for continued learning
3. **Begin taking on** regular sprint work
4. **Consider documenting** anything that could improve this guide

---

**← Previous**: [[Installation Guide]] | **Next**: [[Resources]] →
