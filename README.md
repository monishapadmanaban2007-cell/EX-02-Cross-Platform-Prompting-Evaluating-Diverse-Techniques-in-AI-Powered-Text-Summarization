# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Electric Vehicle" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

## Algorithm
1. Article Selection: Select a technical article on "The Basics of Electric Vehicles" as the input.

2. Goal Definition: Identify the target audience as undergraduate Electrical and Electronics Engineering (EEE) students and define the objective of producing a simple and accurate summary.

3. Basic Prompt: Provide a simple instruction asking the AI to summarize the article on Electric Vehicles.

4. Role Prompt: Assign a specific role, such as an automotive engineering educator, to the AI.

5. Context Prompt: Provide background information about the target audience and the purpose of the summary.

6. Constraint Prompt: Add restrictions such as word limits, simple language, and important points to include.

7. Output Format Prompt: Specify the required structure of the final summary using headings and bullet points.

8. Evaluation: Compare the generated outputs to understand how each prompt structure affects the quality, clarity, and organization of the summary.
# Input Article
# Title: The Basics of Electric Vehicles
Electric vehicles (EVs) are vehicles that use electric motors instead of traditional internal combustion engines. They are powered by rechargeable batteries and produce no direct exhaust emissions.

The main components of an electric vehicle include the battery pack, electric motor, inverter, controller, and charging system. The battery stores electrical energy, while the electric motor converts electrical energy into mechanical energy to move the vehicle.

Electric vehicles work by supplying power from the battery to the motor. The inverter converts DC power from the battery into AC power when required. The motor drives the wheels, and the controller regulates the vehicle's speed and power.

EVs offer several advantages, including reduced air pollution, lower operating costs, high energy efficiency, and less noise. Regenerative braking is another important feature that converts some of the vehicle's kinetic energy into electrical energy during braking.

However, electric vehicles also have limitations, such as high initial cost, limited driving range in some models, charging time, and the need for charging infrastructure.

Electric vehicles are widely used in transportation and are becoming an important technology for sustainable mobility.

## 1. Basic Prompt
A Basic Prompt is a simple instruction given to an AI model to perform a task without additional details or conditions.

### Prompt:
Summarize the given article "The Basics of Electric Vehicles" in a short and understandable manner.

### Output:

Electric vehicles are vehicles powered by rechargeable batteries and electric motors. Their main components include a battery, motor, inverter, and controller. EVs offer benefits such as reduced pollution, lower operating costs, and high energy efficiency. Regenerative braking helps recover energy during braking. However, EVs have limitations such as high initial cost, charging time, and limited charging infrastructure.

## 2. Role Prompt
A Role Prompt assigns a specific role to the AI model to generate a response from a particular perspective.

### Prompt:
Act as an experienced automotive engineering educator. Read the article "The Basics of Electric Vehicles" and prepare a clear summary explaining its main components, working process, advantages, and limitations.
### Output:

Electric vehicles use electric motors and rechargeable batteries to provide vehicle movement.

Their main components are:
- Battery pack – stores electrical energy.
- Electric motor – converts electrical energy into mechanical energy.
- Inverter – converts DC power into AC power when required.
- Controller – regulates speed and power.
EVs operate by supplying battery power to the motor, which drives the wheels. Their advantages include energy efficiency, reduced pollution, and low operating costs. However, high initial cost, charging time, and charging infrastructure are major challenges.
## 3. Context Prompt
A Context Prompt provides background information about the task, target audience, or purpose.

### Prompt:
I am an undergraduate Electrical and Electronics Engineering student learning about electric vehicles. I need to understand this topic for my academic studies. Summarize the article "The Basics of Electric Vehicles" using simple English and explain the important concepts in a beginner-friendly manner.

### Output:

Electric vehicles are vehicles that use electricity instead of petrol or diesel to move.

Important concepts include:
- Battery: Stores electrical energy.
- Electric motor: Converts electrical energy into mechanical energy.
- Inverter: Converts DC electricity into AC electricity when needed.
- Controller: Controls the speed and power of the motor.
- Regenerative braking: Recovers some energy during braking.
EVs reduce pollution and operating costs. However, they may have high purchase costs and require charging stations.

## 4. Constraint Prompt
A Constraint Prompt provides specific rules or limitations that the AI model must follow.

### Prompt:
Summarize the article "The Basics of Electric Vehicles" by following these conditions:

1. Use simple English.
2. Keep the summary between 80 and 100 words.
3. Include the meaning, main components, and working process of EVs.
4. Mention at least two advantages and two limitations.
5. Avoid unnecessary explanations.
6. Do not include information that is not present in the article.

### Output:

Electric vehicles are vehicles powered by rechargeable batteries and electric motors. Their main components include the battery pack, electric motor, inverter, controller, and charging system. The battery supplies electrical energy to the motor, which drives the wheels. EVs provide advantages such as reduced pollution, lower operating costs, high efficiency, and less noise. Regenerative braking helps recover energy during braking. However, EVs have limitations such as high initial cost, charging time, limited driving range in some models, and the need for charging infrastructure.

## 5. Output Format Prompt
An Output Format Prompt specifies how the AI-generated response should be organized or presented.

### Prompt:
Act as an automotive engineering educator. Summarize the article "The Basics of Electric Vehicles" using simple English for undergraduate students.

Follow these instructions:

1. Keep the summary between 100 and 120 words.
2. Include only important information from the article.
3. Explain the concepts in a beginner-friendly manner.
4. Do not add external information.

Present the output using the following format:

Title:
Introduction:
Main Components:
Working:
Advantages:
Limitations:
Conclusion:

### Output:

Title: The Basics of Electric Vehicles

Introduction: Electric vehicles use rechargeable batteries and electric motors instead of traditional engines.

Main Components: Battery pack, electric motor, inverter, controller, and charging system.

Working: The battery supplies electrical energy to the motor. The motor converts it into mechanical energy to drive the wheels.

Advantages: Reduced pollution, lower operating costs, high energy efficiency, and less noise.

Limitations: High initial cost, charging time, limited driving range in some models, and charging infrastructure requirements.

Conclusion: Electric vehicles are an important technology for sustainable transportation.

## Comparative Analysis:

<img width="967" height="282" alt="Screenshot 2026-11-29 111258" src="https://github.com/user-attachments/assets/f739f5df-3666-4419-87ff-cc007c435d1c" />

<img width="960" height="352" alt="Screenshot 2026-11-29 111333" src="https://github.com/user-attachments/assets/0f25b45b-5ab1-48d0-9e76-4656c0d81d05" />

## Result
The experiment compared different prompt structures for summarizing an article on Electric Vehicle (EV) Technology.

The results showed that:
- The Basic Prompt generated a simple and short summary of the article.
- The Role Prompt produced a more technical and informative explanation.
- The Context Prompt generated a beginner-friendly summary suitable for EEE students.
- The Constraint Prompt provided a concise summary by following specific word limits and content requirements.
- The Output Format Prompt produced a well-organized and structured summary with clear headings.
Overall, the experiment demonstrated that different prompt structures influence the quality and organization of AI-generated summaries. Adding role, context, constraints, and output format helped improve the clarity, relevance, and usefulness of the responses for engineering students.

