# Agent-Flow-Validator

System for building, validating, and running interdependent AI agent workflows and state machines in a controlled manner.

Agent-Flow-Validator is a comprehensive framework designed to manage the complexity of interdependent AI agent workflows and state machines. It provides the necessary infrastructure for defining agent behaviors, verifying flow validity, managing data integrity, and scheduling automated operations.

## Features

*   **Workflow Definition:** Define complex agent execution sequences and state transition rules using YAML configuration files.
*   **Validation Engine:** Implement robust testing and validation mechanisms (`regression_test.yaml`, `src/state_machine.test.ts`) to ensure that defined agent workflows comply with system constraints before execution.
*   **Agent Workflow Execution:** Provides specific components for managing AI agent workers, including structured initiation and response handling.
*   **Data Management:** Manages various data entities through schema definitions and mapping utilities (`src/database_types.ts`, `src/member_dto_mapper.ts`).
*   **Configuration Management:** Enables validation of system configurations (`src/configuration_validation.ts`) and provides state-specific variable definitions.
*   **System Monitoring:** Incorporates functionality for tracking processes, results, and scheduler operations (`src/auto_update_scheduler.ts`, `src/bug_report.ts`).
*   **UI Integration:** Includes components for presenting context (e.g., documentation modals, command boxes) that tie data presentation back into the workflow execution state.

## Getting Started

### Prerequisites

*   Node.js runtime environment.
*   Necessary dependencies defined in `package.json`.

### Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/hsignet927/Agent-Flow-Validator.git
    cd Agent-Flow-Validator
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    ```

3.  **Configuration:**
    Review and configure the base file:
    *   `values.yaml` defines core system settings.
    *   `build_workflow.yaml` defines the specific interdependent flows to be managed.

### Usage

The core process involves defining a workflow, validating its integrity, and initiating the associated worker.

1.  **Define the Workflow:** Use the configuration files (`build_workflow.yaml`) to specify the sequence of agent states and transitions.
2.  **Validation:** Run system validations, leveraging the validation logic within the source files to check flow coherency and data types.
3.  **Execution:** Start the agent worker through the execution endpoint (`src/start_ai_agent_worker.ts`).
4.  **Monitoring & Reporting:** Utilize integrated tools to monitor flow progress, view configuration feedback, and report status/errors.

## Repository Structure

The repository is organized around managing the flow, execution, validation, and data handling aspects of the agent system.

*   **`src/`**: Contains the core logic for agent workflow execution, state management, data mapping, utility functions, and component structuring.
*   **`tests/`**: Holds the test suite for all core agent and validation logic.
*   **`build_workflow.yaml`**: Configuration files detailing the structure and steps of specific agent workflows.
*   **`values.yaml`**: Global configuration settings for the entire system.