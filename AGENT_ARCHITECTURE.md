### Agent Workflow

The agent follows an iterative workflow controlled by a planner.

```text
User Question
     |
     v
Agent State
     |
     v
Planner
     |
     v
Select Next Action
     |
     +---- RETRIEVE
     |        |
     |        v
     |   Semantic Retrieval
     |
     +---- CALCULATE
     |        |
     |        v
     |   Financial Calculation
     |
     +---- REPORT
     |        |
     |        v
     |   Report Generation
     |
     +---- FINISH
              |
              v
         Final Answer
```

The planner selects the appropriate action based on the current agent state. Conditional routing directs execution to the relevant tool. The agent continues iteratively until the planner selects the FINISH action.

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
