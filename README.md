# Ex.No.4 – Generate the Prompt and Evaluate the Following Prompt Patterns


### REGISTER NUMBER:212224040174

## Aim

To design and execute prompts using seven different prompt patterns: Zero-shot Prompting, Few-shot Prompting, Chain of Thought Prompting, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting, and evaluate their effectiveness using an evaluation rubric.

## Explanation

To select a use case from Unit 5 and generate a scenario-based report using the prompt patterns studied in Unit 2.

---

## 1. DEFINE THE SCENARIO AND USE CASE

### Scenario

The manufacturing industry is looking to reduce manual monitoring and increase efficiency through automation. The system will utilize IoT devices and embedded controllers to automate equipment, monitor performance, and enable predictive maintenance.

The goal is to streamline the production process, minimize downtime, and enhance energy efficiency.

### Target Audiencegvv

Manufacturing companies, specifically in sectors such as:

- Automotive industries
- Electronics manufacturing
- Food processing industries

### Main Objectives

- Improve production efficiency by 30%.
- Minimize machinery downtime using predictive maintenance.
- Enable real-time monitoring and remote control.
- Reduce energy consumption by optimizing processes.

![Smart Manufacturing](smart-manufacturing.png)

---

## INTRODUCTION

Prompt engineering is the process of designing effective instructions to guide Generative AI systems and obtain accurate and useful responses.

Different prompt patterns help AI systems perform tasks such as generating ideas, analysing information, solving problems, and organizing complex data.

In this experiment, seven prompt patterns are implemented using the smart manufacturing automation scenario.

1. Zero-shot Prompting
2. Few-shot Prompting
3. Chain of Thought Prompting
4. Persona Pattern
5. Reverse Prompting
6. Graph Prompting
7. Active Prompting

The responses are evaluated based on:

- Accuracy
- Clarity
- Relevance
- Completeness
- Usefulness

---

# 1. ZERO-SHOT PROMPTING

## Definition

Zero-shot Prompting is a technique in which the AI is given a task without providing any examples. It generates a response based on its existing knowledge and understanding.

## Example Prompt

"Explain how IoT-based automation can improve manufacturing efficiency. Identify the role of sensors, embedded controllers, and predictive maintenance in reducing machinery downtime."

### AI Response

IoT-based automation improves manufacturing efficiency by connecting machines, sensors, and embedded controllers to monitor production activities.

- **Sensors:** Collect real-time data such as temperature, pressure, and vibration.
- **Embedded Controllers:** Process sensor information and control machinery automatically.
- **Predictive Maintenance:** Identifies possible equipment failures before they occur.

This system helps reduce downtime, improve productivity, and optimize energy consumption.

## Observation

- No examples are required.
- Generates direct responses.
- Suitable for general technical questions.
- Saves time in prompt preparation.

![Zero Shot Prompting](zero-shot-prompting.png)

---

# 2. FEW-SHOT PROMPTING

## Definition

Few-shot Prompting provides the AI with a small number of examples before asking it to perform a similar task. It helps the AI understand the expected format and response pattern.

## Example Prompt

"Classify the following manufacturing equipment conditions based on sensor readings.

**Example 1:**

Input: Machine temperature is normal and vibration is low.

Output: Normal Condition.

**Example 2:**

Input: Machine temperature is high and vibration is increasing.

Output: Maintenance Required.

**Now classify the following:**

Input: Machine temperature is normal, but vibration is unusually high.

Provide the classification and a suitable recommendation."

### AI Response

**Classification:** Warning Condition.

**Recommendation:** Inspect the machine for possible mechanical issues, check bearings and rotating components, and schedule maintenance if the vibration continues.

## Observation

- Uses examples to guide AI responses.
- Improves consistency.
- Produces outputs in the expected format.
- Useful for equipment classification.

![Few Shot Prompting](few-shot-prompting.png)

---

# 3. CHAIN OF THOUGHT PROMPTING

## Definition

Chain of Thought Prompting encourages AI to solve complex problems through structured intermediate steps and provide a clear explanation of the result.

## Example Prompt

"A manufacturing company experiences frequent machine failures and production delays. Analyse the problem systematically and provide a practical solution using IoT sensors, embedded controllers, and predictive maintenance. Present the main steps and explain the final recommendation."

### AI Response

**Step 1: Identify the Problem**

Frequent machine failures and unexpected breakdowns reduce production efficiency.

**Step 2: Collect Data**

Install IoT sensors to monitor temperature, vibration, pressure, and machine performance.

**Step 3: Analyse Performance**

Use data analytics to identify unusual machine behaviour and possible faults.

**Step 4: Implement Predictive Maintenance**

Generate maintenance alerts before equipment failures occur.

**Step 5: Evaluate Results**

Monitor machine performance, downtime, and energy consumption to measure improvements.

**Final Recommendation:**

Implementing an IoT-based predictive maintenance system can help reduce unexpected breakdowns and improve manufacturing productivity.

## Observation

- Provides structured explanations.
- Helps solve complex problems.
- Improves understanding of technical processes.
- Useful for decision-making.

![Chain of Thought Prompting](chain-of-thought-prompting.png)

---

# 4. PERSONA PATTERN

## Definition

Persona Pattern assigns a specific role or identity to the AI so that it responds from a particular professional perspective.

## Example Prompt

"Act as an Industrial IoT Engineer with experience in smart manufacturing. Design an IoT-based automation system for a manufacturing company. Explain the required sensors, embedded controllers, monitoring systems, and predictive maintenance methods."

### AI Response

As an Industrial IoT Engineer, I recommend implementing a smart manufacturing automation system with the following components:

**1. IoT Sensors**

Temperature, vibration, pressure, and energy sensors are used to monitor machine conditions.

**2. Embedded Controllers**

Microcontrollers such as ESP32 or industrial PLCs process sensor data and control equipment.

**3. Monitoring System**

A centralized dashboard displays real-time machine performance and generates alerts.

**4. Predictive Maintenance**

Sensor data is analysed to identify abnormal operating conditions and predict possible failures.

**5. Expected Benefits**

- Reduced machine downtime.
- Improved production efficiency.
- Better energy management.
- Increased equipment reliability.

## Observation

- Generates role-specific responses.
- Provides professional recommendations.
- Improves relevance to the target industry.
- Useful for technical planning.

![Persona Pattern](persona-pattern.png)

---

# 5. REVERSE PROMPTING

## Definition

Reverse Prompting is a technique in which the AI works backwards from a desired output or goal to identify the requirements, information, or instructions needed to achieve it.

## Example Prompt

"I want to develop an IoT-based smart manufacturing system that reduces machine downtime and improves production efficiency. Identify the information required to design this system. Ask me relevant questions about the machinery, sensors, controllers, connectivity, and maintenance requirements. After collecting the information, generate a suitable implementation prompt."

### AI Response

To design an effective smart manufacturing system, the following information is required:

1. What type of manufacturing equipment is used?
2. Which machine parameters should be monitored?
3. Which IoT sensors are available?
4. Which embedded controller or PLC will be used?
5. Is remote monitoring required?
6. What are the major maintenance challenges?

**Generated Design Prompt:**

"Design an IoT-based smart manufacturing system using suitable sensors and embedded controllers. Include real-time monitoring, predictive maintenance, remote control, and energy optimization."

## Observation

- Helps identify missing requirements.
- Works backwards from the desired result.
- Improves prompt quality.
- Useful for project planning and system design.

![Reverse Prompting](reverse-prompting.png)

---

# 6. GRAPH PROMPTING

## Definition

Graph Prompting uses nodes, relationships, and connections to represent information in a structured graphical format. It helps AI organize complex systems and explain how different components interact.

## Example Prompt

"Create a graph representing an IoT-based smart manufacturing system. Show the relationships between sensors, embedded controllers, cloud platforms, data analytics, predictive maintenance, and automated machinery. Explain the flow of information."

### AI Response

The IoT-based smart manufacturing system follows this workflow:

1. Sensors collect machine data.
2. Embedded controllers receive and process sensor readings.
3. Data is transmitted to a cloud platform.
4. Analytics identify abnormal machine conditions.
5. Predictive maintenance generates alerts.
6. Automated controllers take appropriate actions.

### Graph Representation

```mermaid
flowchart TD
    A[IoT Sensors] --> B[Embedded Controllers]
    B --> C[Cloud Platform]
    C --> D[Data Analytics]
    D --> E[Predictive Maintenance]
    E --> F[Maintenance Alerts]
    F --> G[Automated Machinery]
    G --> A
```

## Observation

- Represents complex systems visually.
- Shows relationships between components.
- Improves understanding of workflows.
- Useful for system architecture and process design.

![Graph Prompting](graph-prompting.png)

---

# 7. ACTIVE PROMPTING

## Definition

Active Prompting is a technique in which AI identifies uncertain or incomplete information and asks relevant questions to obtain additional details before generating a final response.

## Example Prompt

"Help design an IoT-based predictive maintenance system for a manufacturing company. Before generating the final solution, identify the missing information and ask questions about machine types, sensor availability, maintenance problems, and monitoring requirements."

### AI Response

To develop an effective predictive maintenance system, I need the following information:

**Question 1:** What type of manufacturing machines are used?

**Question 2:** Which parameters need to be monitored?

**Question 3:** Are IoT sensors already installed?

**Question 4:** Is real-time remote monitoring required?

**Question 5:** What is the main cause of machine downtime?

**Expected Output After Collecting Information:**

A customized IoT-based predictive maintenance solution with suitable sensors, embedded controllers, real-time monitoring, and automated maintenance alerts.

## Observation

- Identifies missing information.
- Encourages interactive communication.
- Improves response relevance.
- Useful for customized industrial solutions.

![Active Prompting](active-prompting.png)

---

# 3. EVALUATION RUBRIC

The seven prompting techniques are evaluated based on the following criteria.

| Evaluation Criteria | Description | Marks |
|---|---|---:|
| Accuracy | Correctness of generated information | 5 |
| Clarity | Understandability of responses | 5 |
| Relevance | Suitability for the manufacturing scenario | 5 |
| Completeness | Coverage of important requirements | 5 |
| Usefulness | Practical value of the generated output | 5 |
| **Total** | | **25** |

### Sample Evaluation Table

| Prompt Type | Score / 25 | Overall Performance |
|---|---:|---|
| Zero-shot Prompting | 21 | Very Good |
| Few-shot Prompting | 23 | Excellent |
| Chain of Thought Prompting | 23 | Excellent |
| Persona Pattern | 22 | Very Good |
| Reverse Prompting | 21 | Very Good |
| Graph Prompting | 24 | Excellent |
| Active Prompting | 23 | Excellent |

*Note: These are illustrative evaluation scores. Actual comparative scores should be recorded after executing the same prompts using different AI tools.*

---

# 4. COMPARISON OF DIFFERENT AI TOOLS

The same prompts can be executed using different Generative AI tools.

| AI Tool | Main Purpose |
|---|---|
| ChatGPT | Generating explanations and structured responses |
| Google Gemini | Analysing information and generating ideas |
| Claude AI | Producing detailed explanations and summaries |
| Microsoft Copilot | Supporting technical research and productivity |

### Comparison Parameters

- Accuracy of generated responses.
- Clarity of explanations.
- Ability to follow prompt instructions.
- Quality of structured outputs.
- Relevance to the manufacturing scenario.

---

# 5. RESULT ANALYSIS

## Best for Simple Information

### Zero-shot Prompting

**Reasons:**
- Direct response generation.
- No examples required.
- Suitable for basic technical questions.

## Best for Consistent Outputs

### Few-shot Prompting

**Reasons:**
- Provides reference examples.
- Improves output consistency.
- Useful for classification tasks.

## Best for Complex Problem Solving

### Chain of Thought Prompting

**Reasons:**
- Encourages structured problem analysis.
- Explains the solution process.
- Useful for technical challenges.

## Best for Professional Responses

### Persona Pattern

**Reasons:**
- Assigns a specific professional role.
- Generates domain-focused recommendations.
- Improves contextual relevance.

## Best for Requirement Identification

### Reverse Prompting

**Reasons:**
- Works backwards from the desired result.
- Identifies necessary information.
- Helps develop better prompts.

## Best for Visual Representation

### Graph Prompting

**Reasons:**
- Shows system relationships.
- Organizes complex information.
- Helps understand industrial workflows.

## Best for Interactive Communication

### Active Prompting

**Reasons:**
- Identifies missing information.
- Asks relevant questions.
- Generates customized solutions.

---

# 6. ADVANTAGES OF PROMPT PATTERNS

- Improves the quality of AI-generated responses.
- Supports complex problem-solving tasks.
- Helps generate structured and relevant information.
- Improves communication between users and AI systems.
- Supports industrial automation planning.
- Helps identify system requirements.
- Enhances productivity and decision-making.

---

# 7. LIMITATIONS

- Different AI tools may generate different responses.
- Incorrect or incomplete prompts may produce inaccurate results.
- Some patterns require additional input and examples.
- Complex prompts may increase response time.
- AI-generated technical recommendations require verification.
- Generated system designs must be validated before industrial implementation.

---

# CONCLUSION

This experiment demonstrated the implementation of seven different prompt patterns using the IoT-based smart manufacturing automation scenario.

Each prompting technique serves a different purpose. Zero-shot Prompting provides direct answers, Few-shot Prompting improves consistency, and Chain of Thought Prompting supports structured problem-solving. Persona Pattern generates professional responses, Reverse Prompting identifies requirements, Graph Prompting represents system relationships, and Active Prompting improves interaction by identifying missing information.

The evaluation demonstrates that selecting the appropriate prompt pattern improves the accuracy, clarity, relevance, and usefulness of Generative AI responses in industrial applications.

---

# RESULT

Thus, the seven different prompt patterns were successfully designed and executed using the smart manufacturing automation scenario, and their outputs were evaluated using an evaluation rubric.
