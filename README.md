# CSE476 – Multi-Agent Timetable Negotiation System

## 📌 Project Overview

The **Multi-Agent Timetable Negotiation System** is a Python-based project that simulates a multi-agent approach to university timetable scheduling.

The system involves multiple department agents that propose timetable arrangements based on their individual requirements and preferences. A Mediator Agent coordinates the negotiation process, while a Room Manager and Python-based Validator help ensure that the final timetable satisfies scheduling constraints.

The project also demonstrates **disruption recovery**, where the system repairs the timetable when a classroom becomes unavailable.

## 🎯 Objectives

- Simulate a multi-agent system for university timetable scheduling.
- Distribute scheduling responsibilities among department-specific agents.
- Coordinate timetable proposals through a Mediator Agent.
- Detect room and faculty scheduling conflicts.
- Validate room capacity and laboratory requirements.
- Demonstrate timetable recovery after classroom unavailability.
- Compare a single-agent baseline with a multi-agent approach.

## 🏗️ System Architecture

The project consists of the following components:

### 1. Mediator Agent
Coordinates the negotiation process, collects proposals from department agents, combines schedules, and commits the final timetable.

### 2. Department Agents
Three department agents represent:

- Department A – CSE
- Department B – ECE
- Department C – Mechanical Engineering

Each department agent proposes timetable arrangements according to its department's requirements and preferences.

### 3. Room Manager Agent
Manages classroom information, room capacities, and classroom availability. It reports conflicts when a room becomes unavailable.

### 4. Python Validator
Checks the timetable against hard scheduling constraints, including:

- Room clashes
- Faculty clashes
- Room capacity violations
- Laboratory room requirements
- Consecutive laboratory slots

### 5. Disruption Recovery
When room R2 becomes unavailable on Tuesday, the system identifies affected sections and reallocates them to alternative rooms.

## ⚙️ Technologies Used

- Python
- JSON
- CSV
- Python Standard Library

## 📂 Project Structure

```text
CSE476_MultiAgent_Submission/
│
├── main.py
├── message_log.jsonl
├── single_agent_schedule.json
├── multi_agent_schedule.json
├── results_table.csv
└── results_report.txt
```

## 🚀 How to Run

### Prerequisites

- Python 3 installed
- Visual Studio Code or any Python-supported IDE

### Execution

1. Download or clone the project.
2. Open the project folder in VS Code.
3. Open the terminal.
4. Run the following command:

```bash
python main.py
```

The program executes the timetable negotiation simulation and generates the result files.

## 📊 Results

The executed simulation produced the following results:

| Evaluation Metric | Single-Agent | Multi-Agent |
|---|---:|---:|
| Hard-rule violations | 3 | 0 |
| Preferences satisfied | 3/6 | 5/6 |
| Negotiation rounds | N/A | 3 |
| Messages exchanged | N/A | 24 |
| Sections moved after disruption | N/A | 2 |

The multi-agent simulation produced a timetable with zero hard-rule violations and successfully repaired the schedule after the classroom disruption.

## 📄 Output Files

| File | Description |
|---|---|
| `single_agent_schedule.json` | Single-agent baseline timetable |
| `multi_agent_schedule.json` | Final multi-agent timetable |
| `message_log.jsonl` | Simulated agent communication log |
| `results_table.csv` | Performance comparison |
| `results_report.txt` | Summary of execution results |

## 🔍 Key Features

- Department-specific scheduling preferences
- Multi-agent negotiation simulation
- JSON-based message exchange
- Rule-based timetable validation
- Classroom capacity checking
- Laboratory scheduling constraints
- Classroom disruption recovery
- Single-agent and multi-agent comparison

## ⚠️ Implementation Note

This version implements a **deterministic multi-agent simulation using Python**. Agent communication and negotiation are simulated through predefined proposals and message logs. It does not currently make external LLM API calls.

The project demonstrates the architecture and workflow of a multi-agent timetable negotiation system and can be extended with actual LLM-powered agents in future development.

## 👨‍💻 Author

**Ravi Raj**

CSE476 – Multi-Agent System Practical Project
