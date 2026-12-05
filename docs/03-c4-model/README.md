# C4 model

The C4 model shows the architecture as maps at different zoom levels, from the whole system
down to code. Each level answers a different question. These pages are the single source for the
diagrams; [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The bot as one box, its owner and the external systems it talks to | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable parts (job, workflow, state files) and how they talk | Technical people |
| 3 | [03-component.md](03-component.md) | The modules inside the notice check job | Developers |
| 4 | [04-code.md](04-code.md) | Not applicable here: no domain model worth a diagram | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the containers run | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b><br/>[Person]"])
    s["<b>Software system</b><br/>[Software System]"]
    c["<b>Container</b><br/>[Container]"]
    k["<b>Component</b><br/>[Component]"]
    x["<b>External system</b><br/>[External System]"]
    d[("<b>Data store</b><br/>[Container]")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Names used on every page

| Name | C4 type | Meaning |
|------|---------|---------|
| Owner | Person | Creates the Telegram bot, sets the secrets and receives the messages |
| AIUB Notice Bot | Software system | The whole bot |
| Workflow Schedule | Container | The GitHub Actions workflow: cron, manual start, state commit |
| Notice Check Job | Container | The Python 3.12 script that runs one check |
| State Files | Container | JSON and text files in the repository's `state/` folder |
| Orchestrator, Scraper, Classifier, Notifier | Components | The four modules inside the Notice Check Job |
| AIUB Notices Page | External system | The notices listing on the university website |
| Optional Proxy | External system | A proxy with a Bangladesh exit, used only for the scrape when `AIUB_PROXY` is set |
| GitHub Models API | External system | Chat API that returns a category and a summary |
| Telegram Bot API | External system | Delivers messages to the owner's chat |

## Notation rules used here

1. Each element shows its name, its type in brackets, its technology and a one-line responsibility.
2. Each arrow has one direction and a label with a verb and the protocol.
3. Each diagram has a heading that says its level and scope.
4. Each diagram has at most about 15 elements.
5. Names match across all levels, arc42, the ADRs and the RTM.
6. Only what the code or config shows appears. Operating-system behaviour is not drawn.
