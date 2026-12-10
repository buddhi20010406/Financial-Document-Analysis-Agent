
# Agent Architecture

## Agent Workflow

The Financial Document Analysis Agent follows an iterative workflow controlled by a planner using LangGraph.

The planner determines the next action based on the current agent state. Conditional routing directs execution to the appropriate node. The workflow continues until the planner selects the FINISH action.

### Architecture Diagram

```mermaid
flowchart TD
    A([User Question]) --> B[Agent State]
    B --> C[Planner]
    C --> D{Select Next Action}

    D -->|RETRIEVE| E[Semantic Retrieval]
    D -->|CALCULATE| F[Financial Calculation]
    D -->|REPORT| G[Report Generation]
    D -->|FINISH| H([Final Answer])

    E --> I[Update Agent State]
    F --> I
    G --> I

    I --> C

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style C fill:#ede9fe,stroke:#7c3aed,color:#111827
    style D fill:#fef3c7,stroke:#d97706,color:#111827
    style H fill:#dcfce7,stroke:#16a34a,color:#111827
```

### Project Architecture Components

| Component | Responsibility |
|---|---|
| Agent State | Maintains the current question and workflow information |
| Planner | Determines the next action |
| Retrieval | Finds relevant financial information |
| Calculation | Performs numerical financial analysis |
| Report Generation | Produces the final analysis report |
| Conditional Routing | Directs execution between actions |
| Termination | Stops execution when the task is completed |

### Workflow Description

1. **User Question:** Receives a financial analysis question.
2. **Agent State:** Stores the question and relevant workflow information.
3. **Planner:** Determines which action should be executed next.
4. **Action Execution:** Performs retrieval, calculation, or report generation.
5. **Conditional Routing:** Directs the workflow to the selected action.
6. **State Update:** Updates the agent state after executing an action.
7. **Termination:** When FINISH is selected, the workflow terminates and returns the final answer.
