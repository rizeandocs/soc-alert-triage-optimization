# CrowdStrike Falcon Complete: SOC Alert Triage Optimization

## Overview
This project analyzes how a security operations center does balance detection coverage against analyst labor cost by choosing an alert-score threshold and a staffing level. It identifies every efficient combination using a Pareto frontier analysis.

## Business Problem
Deciding which alerts are just noise and which alerts we need to investigate further are one of the most difficult parts of a SOC analyst job. An analyst can spend time on alerts that are just noise and ignore the important ones. The solution for this is building a model that can optimizes alert threshold and staff to be more efficient. If we start to hire more analyst or lowering the threshold it would catch more attacks but it will cost more, at the same time cutting staff saves money but it puts a company in risk for an attack, per IBM, 4.44 million on average.

## Status
Part 1: Optimization Engine (Unit 11) Complete

Part 2: Constraint-Aware Decision Agent Complete

### What It Does

The optimization system looks at 100 possible combinations of the alert limit and number of analysts for each shift to produce a Pareto frontier of feasible solutions with an acceptable compromise between the detection rate and minimization of labour.

### Key Findings

- Only 7% of the proposed solutions are Pareto-optimal.
- It is recommended to avoid the other 93 solutions.
- Key strategic points on the frontier include detection priority (threshold of 30 takes 12 analysts to reach the 94.5% detection level), cost priority (threshold of 50 will save $15768 with 3 analysts) and balanced option (threshold of 40 requires 6 analysts to achieve 86.0% detection and the $10512 savings).

![Pareto frontier analysis](images/pareto_frontier_analysis.png)

## Technical Approach

- **Data:** One hundred synthetic combinations were created by multiplying 10 levels of alerting threshold by 10 levels of labour staffing. The prompt as well as the data generation process are explained in file `data/data_generation_prompt.txt`. The daily labour cost is converted into savings, making both criteria to be “the bigger the better”.
- **Pareto frontier:** Each combination is tested for both criteria when compared to all other combinations. A combination is dominated if there is another combination that satisfies at least both of the criteria, and outperforms the first combination on at least one criterion.
- **Strategies:** Five strategic points (balancing point, equity point, priority of detection, priority of cost and weighted point in 60/40 ratio) are determined on the frontier.

## Limitations

The information provided is synthetic and includes just 100 combinations. The model is based on two decision variables and two objectives while assuming that all analysts work equally well at a constant hourly rate. No business constraints in Part 1 and the balanced one is an average of 17 minutes which is slightly more than the target of 15 minutes my proposal set. Part 2 is adding the constraints (20 minutes time-limit). These constraint values (4 analysts, $18,000 and 20 minutes) are just assumptions for this project and not actual CrowdStrike data.

### Running the Analysis

1. Make sure you have the necessary libraries of `pandas`, `numpy`, `matplotlib`
2. Launch `optimization_engine.ipynb`
3. Run all of the cells from start to finish
4. The outputs will be automatically stored in the `images/` directory

## Part 2: Constraint-Aware Decision Agent

### What It Does
The decision agent takes the Pareto frontier from Part 1 and applies:
1. Constraints to filter feasible solutions
2. A heuristic decision logic that considers the context of the current business
3. Transparency of reccomendations with explanations

### Key Findings
- Implemented 3 business constraints (minimum 4 analysts on each shift, $18,000 per day labour cost in total and 20 minutes average critical response)
- 3 of the 7 Pareto optimal solutions were feasible
- Agent was able to successfully make adjustments in all 3 scenarios (threat surge, budget cut, normal operations)
- With a threshold of 40 and 6 analysts per shift, the detection rate is 86.0% and $10,512 saved per day, which is the final reccomendation 

### Agent Features
- **Input**: Business context (priority, urgency, budget pressure)
- **Output**: Particular action plan with justification
- **Explainability**: Plain-language narrative outlining how the reccomendation was derived
- **Testability**: The ability to reproduce the recommendation when applied to other similar contexts

### Running the Agent
1. Complete Part 1 first (optimization engine)
2. Run all Part 2 cells in `optimization_engine.ipynb`
3. Customize scenarios in Part 2.4 to test different business conditions
4. Review the final recommendation in Part 2.6 and in `FINAL_RECOMMENDATION.txt`

### Project Structure
```
soc-alert-triage-optimization/
├── README.md
├── FINAL_RECOMMENDATION.txt
├── optimization_engine.ipynb
├── requirements.txt
├── data/
│   ├── soc_alert_data.csv
│   └── data_generation_prompt.txt
└── images/
    ├── data_exploration.png
    ├── pareto_frontier_analysis.png
    ├── feasible_region.png
    ├── scenario_recommendations.png
    ├── agent_decision_process.png
    └── final_recommendation_summary.png
```

### Next Steps
- Record executive presentation video: completed and submitted
- Future improvements: use real SOC data, add analyst experience and fatigue, and build the response-time limit into the optimization itself

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Setup

1. Clone the repository
2. Install the packages: `pip install -r requirements.txt`
3. Open `optimization_engine.ipynb` in Jupyter or VS Code
4. Click "Restart & Run All" to reproduce the analysis