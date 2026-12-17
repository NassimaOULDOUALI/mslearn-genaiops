# GenAIOps with Microsoft Foundry

Applied GenAIOps experiments completed by Nassima Ould Ouali,
AI Research Engineer at Hi! PARIS / Institut Polytechnique de Paris.

Based on the Microsoft Learning mslearn-genaiops training repository,
with additional experiments, infrastructure fixes, and monitoring analysis.

## Technical Overview

This project explores the operational lifecycle of LLM-powered agents,
using the Adventure Works Trail Guide Agent as an experimental use case.

## Technology Stack

- Microsoft Foundry
- Azure AI Services
- GPT-5 and GPT-5-mini
- Azure Developer CLI
- Infrastructure as Code with Bicep
- Python
- Azure Monitor and Application Insights
- OpenTelemetry
- Git and GitHub Actions
- Microsoft Entra ID and OIDC

## 1. Prompt Engineering and Optimization

A controlled 2x2 experimental design was conducted using two models
and two prompt configurations, with five test scenarios per configuration.

### Experimental Results

| Model | Baseline V3 | Optimized V4 | Total Token Reduction |
|---|---:|---:|---:|
| GPT-5-mini | 11,877 | 10,658 | 10.26% |
| GPT-5 | 15,082 | 13,164 | 12.72% |

### GPT-5-mini Token Breakdown

| Metric | V3 | V4 | Reduction |
|---|---:|---:|---:|
| Input tokens | 829 | 439 | 47.04% |
| Output tokens | 11,048 | 10,219 | 7.50% |
| Total tokens | 11,877 | 10,658 | 10.26% |

Manual evaluation of GPT-5-mini yielded 65/75 for V3 and
66/75 for V4. These scores are exploratory and include a provisional
assessment of one response.

Results should not be interpreted as production safety certification
or statistically significant improvements.

## 2. Automated Cloud Evaluation

The evaluation pipeline uses Microsoft Foundry cloud evaluators
and a dataset of 89 pre-generated query-response pairs.

Evaluation criteria:

- Intent Resolution
- Relevance
- Groundedness

The exercise explores LLM-as-a-Judge evaluation and its integration
into automated CI/CD workflows.

Run the evaluation:

    python src/evaluators/evaluate_agent.py

## 3. LLM Observability and Monitoring

Four prompt versions were instrumented using OpenTelemetry,
with five test scenarios per version.

Monitoring metrics include:

- End-to-end latency
- Input and output token consumption
- Per-interaction performance
- Distributed trace and span hierarchy
- Response-length variability

Run the monitoring pipeline:

    python src/tests/run_monitoring.py

Inspect distributed traces:

    python src/tests/check_traces.py

Aggregated runtime measurements are available in:

    experiments/monitoring/summary.csv

## 4. Infrastructure Improvements

Additional Bicep fixes were introduced to address concurrent
Microsoft Foundry provisioning operations.

The changes include:

- Configurable Foundry account naming
- Explicit provisioning dependencies
- Sequential model and project provisioning
- Support for the optimized V4 prompt in monitoring scripts

## Getting Started

Prerequisites:

- Python 3.9+
- Azure CLI
- Azure Developer CLI
- Azure subscription with Microsoft Foundry access

Clone the repository:

    git clone git@github.com:NassimaOULDOUALI/mslearn-genaiops.git
    cd mslearn-genaiops

Provision infrastructure:

    azd auth login
    azd up

Configure the Python environment:

    python -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt

Generate local environment configuration:

    azd env get-values > .env

Configure MODEL_NAME and AGENT_NAME according to the deployed resources.

## Key Takeaways

- Prompt optimization can significantly reduce input token consumption.
- Reasoning and output tokens must be measured independently.
- Token efficiency alone is insufficient to establish response quality.
- Automated evaluation complements manual qualitative assessment.
- Distributed tracing enables systematic LLM performance analysis.
- Explicit infrastructure dependencies improve deployment reliability.

## Author

**Nassima Ould Ouali**

AI Research Engineer — Hi! PARIS / Institut Polytechnique de Paris

## Acknowledgments

Original training materials and repository:
[Microsoft Learning — mslearn-genaiops](https://github.com/MicrosoftLearning/mslearn-genaiops).
