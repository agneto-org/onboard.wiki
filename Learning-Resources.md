# Learning Resources

## Architecture Documentation

### C4 Model

The C4 model provides a way to visualize software architecture at different levels of abstraction.

**Levels:**
1. **Context** - System context diagram showing how your system fits in the world
2. **Container** - High-level technology choices and how containers communicate
3. **Component** - Component diagram within each container
4. **Code** - Class diagrams and implementation details

**Resources:**
- Official documentation: [c4model.com](https://c4model.com/)
- Practice creating diagrams for existing projects

### Mermaid

Mermaid is a JavaScript-based diagramming tool that renders Markdown-inspired text definitions.

**Diagram Types:**
- Flowcharts
- Sequence diagrams
- Class diagrams
- State diagrams
- Entity relationship diagrams
- Gantt charts

**Resources:**
- Official documentation: [mermaid.js.org](https://mermaid.js.org/)
- Live editor: [mermaid.live](https://mermaid.live/)

**Example Mermaid Diagram:**

```mermaid
graph TD
    A[Client] --> B[Load Balancer]
    B --> C[Web Server 1]
    B --> D[Web Server 2]
    C --> E[Database]
    D --> E
```

---

**Next Step:** Track your progress with the [Setup Checklist](Setup-Checklist).
