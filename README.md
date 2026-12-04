# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.


**REGISTER NUMBER:**   212225060233

**NAME:**  Ruthra

## 1. AIM

To develop a prompt-based application using ChatGPT to organize daily tasks, manage study schedules, schedule reminders, suggest wellness tips and answer general queries by using simple and advanced prompt designs.

## 2. OBJECTIVES

1. To understand the development of prompt-based applications using Large Language Models (LLMs).
2. To design prompts for managing daily activities.
3. To organize tasks based on priority and deadlines.
4. To generate personalized study schedules.
5. To provide reminders and wellness suggestions.
6. To improve AI responses through advanced prompt engineering techniques.
7. To develop a simple Python-based prototype for a personal productivity assistant.

## 3. AI TOOLS REQUIRED

| S.No. | AI Tool | Purpose |
|---|---|---|
| 1 | ChatGPT | Main AI assistant and prompt generation |
| 2 | Google Gemini | Alternative response generation and comparison |
| 3 | Microsoft Copilot | Prompt improvement and Python programming assistance |

**Programming Requirements:**
- Python 3
- VS Code / Python IDLE
- Internet connection (for online AI tools)

## 4. INTRODUCTION

A Personal Productivity Assistant is an AI-powered application designed to help users manage their daily activities effectively.

Large Language Models (LLMs) such as ChatGPT can understand natural language instructions and generate useful responses based on user requirements.

A productivity assistant can perform different tasks, such as:

- Organizing daily activities.
- Managing study schedules.
- Tracking assignment deadlines.
- Providing reminders.
- Suggesting wellness tips.
- Answering general questions.

In this experiment, ChatGPT is used to develop a prompt-based personal productivity assistant. Different levels of prompts are designed, starting from simple instructions and progressing towards advanced and personalized prompts.

## 5. PROBLEM STATEMENT

Students often face difficulties managing academic activities, assignments, examinations, project work and personal tasks.

Manual planning may result in missed deadlines, poor time management and difficulty balancing academic and personal activities.

Therefore, a Personal Productivity Assistant is proposed to organize daily tasks, suggest suitable schedules, provide reminders and generate useful recommendations through natural language interaction.

## 6. PROPOSED APPLICATION
<img width="1900" height="1079" alt="image" src="https://github.com/user-attachments/assets/9b5a139e-a5c7-4ca8-844b-2cc5deafac9e" />


### Application Name: Smart Student Productivity Assistant

**Target Users:** College Students.

### Main Features

**1. Daily Task Manager**

- Accepts tasks through natural language.
- Organizes tasks according to priority.
- Tracks completed and pending activities.
- Provides daily task summaries.

**2. Smart Study Scheduler**

- Creates daily study timetables.
- Allocates time for different subjects.
- Considers assignment deadlines.
- Helps balance study and personal activities.

**3. Reminder Manager**

- Accepts reminder requests.
- Organizes reminders based on time.
- Identifies upcoming deadlines.
- Helps users remember important activities.

**4. Wellness Tips Generator**

- Suggests regular breaks.
- Provides hydration reminders.
- Recommends healthy study habits.
- Encourages a balanced daily routine.

**5. General Query Assistant**

- Answers academic questions.
- Explains difficult concepts.
- Provides study suggestions.
- Helps with everyday queries.

## 7. SYSTEM ARCHITECTURE

### Block Diagram

User Input → Prompt Processing → ChatGPT / LLM → Response Generation → Task Organization → User Output

### Explanation

1. **User Input:** The user enters a task or question using natural language.
2. **Prompt Processing:** The application converts the request into a suitable prompt.
3. **LLM Processing:** ChatGPT processes the prompt and understands the user's requirements.
4. **Response Generation:** The AI generates an appropriate response.
5. **Task Organization:** The response is used to organize tasks, schedules and reminders.
6. **User Output:** The application displays the generated information.

## 8. PROMPT DESIGN – FROM SIMPLE TO ADVANCED

Different prompt designs are used to improve the functionality of the personal productivity assistant.

### 8.1 LEVEL 1 – SIMPLE PROMPT
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/b02ccdac-3c9d-409f-9396-871fbcc109f3" />

**Definition:**

A simple prompt is a basic instruction given to an AI tool to obtain a direct response.

**Prompt:**

"Help me organize my daily tasks."

**AI Tool Used:** ChatGPT.

**Sample Generated Output:**

Here is a simple daily task schedule:

1. 8:00 AM – Review study materials.
2. 10:00 AM – Complete college assignments.
3. 2:00 PM – Work on project activities.
4. 5:00 PM – Revise important topics.
5. 8:00 PM – Prepare for the next day.

**Observation:**

The AI generated a basic daily schedule, but it did not consider specific deadlines, priorities or personal requirements.

### 8.2 LEVEL 2 – STRAIGHTFORWARD PROMPT
<img width="1400" height="883" alt="image" src="https://github.com/user-attachments/assets/9db4bd27-8bdd-4973-ae5d-5fd8daf76c53" />

**Definition:**

A straightforward prompt gives clear instructions about the expected task and output.

**Prompt:**

"Act as a personal productivity assistant. Organize my daily college activities, including attending classes, completing assignments, studying technical subjects and working on projects. Present the schedule in a table with time and activity."

**AI Tool Used:** ChatGPT.

**Sample Generated Output:**

| Time | Activity |
|---|---|
| 8:00 AM – 9:00 AM | Review previous lessons |
| 9:00 AM – 4:00 PM | College activities |
| 4:30 PM – 5:30 PM | Complete assignments |
| 5:30 PM – 6:30 PM | Project development |
| 7:00 PM – 8:00 PM | Technical subject revision |
| 8:00 PM – 8:30 PM | Prepare next-day tasks |

**Observation:**

The response became more organized because the prompt clearly explained the required activities and output format.

### 8.3 LEVEL 3 – PERSONA-BASED PROMPT
<img width="680" height="383" alt="image" src="https://github.com/user-attachments/assets/e281ad8a-d194-49f7-b898-01a14491c783" />

**Definition:**

Persona-Based Prompting assigns a specific role to the AI tool to generate responses from that perspective.

**Prompt:**

"Act as an experienced student productivity coach. Help a college student manage academic activities, assignments, project deadlines and personal tasks. Create a practical daily schedule, arrange tasks based on priority and suggest methods to avoid missing deadlines. Use simple English and a clear table."

**AI Tool Used:** ChatGPT.

**Sample Generated Output:**

As a Student Productivity Coach, I recommend the following task organization:

| Priority | Task | Suggested Action |
|---|---|---|
| High | Assignment submission | Complete first |
| High | Exam preparation | Revise important topics |
| Medium | Project development | Allocate focused time |
| Medium | Programming practice | Practise coding |
| Low | Organizing notes | Complete during free time |

**Productivity Tips:**

1. Complete important tasks first.
2. Divide large assignments into smaller activities.
3. Avoid unnecessary distractions.
4. Take short breaks between study sessions.
5. Review completed tasks at the end of the day.

**Observation:**

The AI generated a more practical response by acting as a productivity coach.

### 8.4 LEVEL 4 – CONTEXT-BASED PROMPT

**Definition:**

Context-Based Prompting provides background information and specific user requirements to generate relevant responses.

**Prompt:**

"I am a college ECE student. I need to manage my college classes, Digital Electronics, Electronic Circuits, Python programming, assignments, project work and competitive exam preparation. Create a balanced daily timetable. Include breaks and prioritize academic deadlines. Do not overload the schedule."

**AI Tool Used:** ChatGPT.

**Sample Generated Output:**

| Time | Activity |
|---|---|
| 6:30 AM – 7:00 AM | Morning preparation |
| 7:00 AM – 7:45 AM | Competitive exam preparation |
| College hours | Classes and academic activities |
| 4:30 PM – 5:15 PM | Assignment completion |
| 5:15 PM – 5:30 PM | Short break |
| 5:30 PM – 6:15 PM | Digital Electronics revision |
| 6:15 PM – 7:00 PM | Project work |
| 7:00 PM – 7:30 PM | Personal time |
| 7:30 PM – 8:00 PM | Python practice |
| Before sleep | Review next-day tasks |

**Observation:**

The AI generated a more personalized timetable because the prompt included the student's academic background and study requirements.

### 8.5 LEVEL 5 – ADVANCED PROMPT

**Definition:**

An advanced prompt combines role assignment, context, specific instructions, constraints and output format to generate a more complete response.

**Prompt:**

"Act as an intelligent Personal Productivity Assistant for a college student.

Your responsibilities are:

1. Organize daily tasks according to priority.
2. Create a realistic study timetable.
3. Track pending assignments and project deadlines.
4. Suggest suitable reminder times.
5. Provide simple wellness tips.
6. Answer general academic questions.

Requirements:

- Use simple English.
- Display tasks in a table.
- Identify high-priority activities.
- Avoid overlapping schedules.
- Include short breaks.
- Do not create unrealistic study schedules.
- Ask for missing information when necessary.

At the end, provide a short daily summary and a list of pending tasks."

**AI Tool Used:** ChatGPT.

**Sample Generated Output:**

**Personal Productivity Assistant – Daily Report**

**Today's Task Schedule:**

| Task | Priority | Status |
|---|---|---|
| Complete assignment | High | Pending |
| Revise Digital Electronics | High | Pending |
| Practise Python | Medium | Pending |
| Work on project | Medium | Pending |
| Organize notes | Low | Pending |

**Suggested Reminders:**

- Assignment completion – 5:00 PM.
- Subject revision – 6:00 PM.
- Project work – 7:00 PM.

**Wellness Suggestions:**

1. Take short breaks during study sessions.
2. Drink water regularly.
3. Maintain a consistent sleep schedule.
4. Avoid continuous screen usage without breaks.

**Daily Summary:**

Complete high-priority academic activities first and allocate the remaining time to project development and revision.

**Observation:**

The advanced prompt generated a complete productivity plan with task management, reminders, scheduling and wellness recommendations.

## 9. PYTHON IMPLEMENTATION

### Aim

To create a simple command-line prototype of a Personal Productivity Assistant using Python.

### Python Code

```python
from datetime import datetime

tasks = []

def add_task():
    task = input("Enter your task: ")
    priority = input("Enter priority (High/Medium/Low): ")
    deadline = input("Enter deadline: ")

    tasks.append({
        "task": task,
        "priority": priority,
        "deadline": deadline,
        "status": "Pending"
    })

    print("Task added successfully!")


def view_tasks():

    if not tasks:
        print("No tasks available.")
        return

    priority_order = {
        "high": 1,
        "medium": 2,
        "low": 3
    }

    sorted_tasks = sorted(
        tasks,
        key=lambda x: priority_order.get(
            x["priority"].lower(), 4
        )
    )

    print("\n--- DAILY TASK LIST ---")

    for i, task in enumerate(sorted_tasks, 1):
        print(f"\nTask {i}: {task['task']}")
        print("Priority:", task["priority"])
        print("Deadline:", task["deadline"])
        print("Status:", task["status"])


def complete_task():

    view_tasks()

    if not tasks:
        return

    try:
        number = int(input("\nEnter task number to complete: "))

        if 1 <= number <= len(tasks):
            tasks[number - 1]["status"] = "Completed"
            print("Task completed successfully!")
        else:
            print("Invalid task number.")

    except ValueError:
        print("Please enter a valid number.")


def wellness_tip():

    tips = [
        "Take a short break after focused study.",
        "Drink water regularly.",
        "Maintain a balanced daily routine.",
        "Avoid unnecessary screen time.",
        "Get sufficient sleep."
    ]

    print("\nWellness Tip:")
    for tip in tips:
        print("-", tip)


def main():

    while True:

        print("\n===== PERSONAL PRODUCTIVITY ASSISTANT =====")
        print("1. Add Task")
        print("2. View Tasks")
        print("3. Complete Task")
        print("4. Wellness Tips")
        print("5. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_task()

        elif choice == "2":
            view_tasks()

        elif choice == "3":
            complete_task()

        elif choice == "4":
            wellness_tip()

        elif choice == "5":
            print("Thank you for using the assistant!")
            break

        else:
            print("Invalid choice. Try again.")


if __name__ == "__main__":
    main()
```

### Explanation of the Python Program

1. **Add Task:** Accepts a task, priority and deadline from the user.
2. **View Tasks:** Displays all available tasks according to priority.
3. **Complete Task:** Updates the status of a selected task.
4. **Wellness Tips:** Displays simple wellness recommendations.
5. **Exit:** Terminates the application.

**Note:** This is a basic local prototype. It demonstrates task management and wellness features using Python. The actual ChatGPT integration and automatic notifications require additional API and reminder-service integration.

## 10. SAMPLE PROGRAM OUTPUT
<img width="752" height="643" alt="image" src="https://github.com/user-attachments/assets/150ffba0-4a5a-4215-bf63-04908ce5e44c" />

```text
===== PERSONAL PRODUCTIVITY ASSISTANT =====

1. Add Task
2. View Tasks
3. Complete Task
4. Wellness Tips
5. Exit

Enter your choice: 1

Enter your task: Complete ECE assignment
Enter priority: High
Enter deadline: Today

Task added successfully!
```

**Viewing Tasks:**

```text
--- DAILY TASK LIST ---

Task 1: Complete ECE assignment
Priority: High
Deadline: Today
Status: Pending
```

**Wellness Tips:**

```text
Wellness Tip:
- Take a short break after focused study.
- Drink water regularly.
- Maintain a balanced daily routine.
- Get sufficient sleep.
```

## 11. SIMULATING NATURAL LANGUAGE INTERACTION

The assistant can also be tested using natural language prompts.

| User Input | Expected AI Response |
|---|---|
| Help me plan my day | Generates a daily schedule |
| I have an assignment tomorrow | Suggests a priority and completion plan |
| Give me a study timetable | Creates a study schedule |
| Suggest a wellness tip | Provides a wellness recommendation |
| What tasks are pending? | Lists pending activities |

**Sample Interaction:**

**User:** I have two assignments and one programming test tomorrow. Help me plan.

**AI Assistant:**

You have three important academic activities.

Suggested plan:

1. Complete the first assignment.
2. Complete the second assignment.
3. Revise important programming concepts.
4. Practise a few programming questions.
5. Review all completed work before sleeping.

The programming test and assignments should be treated as high-priority tasks.

## 12. PERSONALIZATION AND MEMORY

Personalization allows an AI assistant to adapt its responses according to user preferences.

For example:

- Preferred language: Simple English.
- Preferred schedule: Table format.
- Main focus: Academic activities.
- Preferred study method: Short study sessions with breaks.
- Task organization: High, Medium and Low priority.

The assistant can use these preferences as context when generating future prompts.

**Example Prompt:**

"Remember the preferences supplied in this session: I prefer simple English, timetable-based planning and priority-wise task organization. Use these preferences when creating my next daily schedule."

**Observation:**

Providing user preferences helps generate more relevant and consistent responses. Persistent memory would require an appropriate storage mechanism and user consent.

## 13. TESTING AND EVALUATION

The application is tested using different inputs to verify whether the expected features work correctly.

### Test Case Table

| Test Case | Input | Expected Output |
|---|---|---|
| TC01 | Add a new task | Task added successfully |
| TC02 | View tasks | Displays task list |
| TC03 | Select a high-priority task | Displays high-priority task first |
| TC04 | Complete a task | Status changes to Completed |
| TC05 | Request wellness tips | Displays wellness suggestions |
| TC06 | Enter an invalid menu choice | Displays an error message |

### Evaluation Criteria

1. Accuracy – Correctness of generated responses.
2. Relevance – Whether the response matches user requirements.
3. Clarity – Whether the response is easy to understand.
4. Personalization – Whether the response considers user preferences.
5. Usability – Whether the application is easy to use.

### Sample Evaluation

| Prompt Level | Accuracy | Relevance | Personalization |
|---|---|---|---|
| Simple | Good | Medium | Low |
| Straightforward | Good | Good | Medium |
| Persona-Based | Very Good | Very Good | Medium |
| Context-Based | Very Good | Very Good | High |
| Advanced | Very Good | Excellent | High |

**Note:** This is an illustrative evaluation. Actual ratings should be assigned after executing the prompts and checking their responses.

## 14. COMPARISON OF SIMPLE AND ADVANCED PROMPTS

| Parameter | Simple Prompt | Advanced Prompt |
|---|---|---|
| Instructions | Basic | Detailed |
| Context | Limited | More information |
| Output | General response | Structured response |
| Personalization | Limited | Higher |
| Task Management | Basic | Priority-based |
| Wellness Tips | General | Contextual |
| Overall Usefulness | Moderate | High |

### Analysis

Simple prompts are useful for obtaining quick answers and basic suggestions.

Advanced prompts are more effective when the application requires multiple functions, such as task management, scheduling, reminders and personalized recommendations.

Providing context, assigning a role and specifying output requirements improves the usefulness of the generated responses.

## 15. ADVANTAGES OF THE PROPOSED APPLICATION

1. Saves time in organizing daily activities.
2. Helps manage academic deadlines.
3. Improves task prioritization.
4. Provides personalized study schedules.
5. Encourages balanced daily routines.
6. Supports natural language interaction.
7. Can be extended with AI APIs and notification systems.

## 16. FUTURE ENHANCEMENTS

1. Integrate ChatGPT API for real-time AI responses.
2. Add voice-based interaction.
3. Integrate Google Calendar for scheduling.
4. Add automatic notifications and reminders.
5. Store tasks using a database.
6. Develop a mobile application.
7. Add multilingual support.

## 17. CONCLUSION

Thus, a prompt-based Personal Productivity Assistant was successfully designed using ChatGPT and Python.

Different prompt designs, including simple, straightforward, persona-based, context-based and advanced prompting, were implemented to improve the quality of AI-generated responses.

A Python-based prototype was also developed to manage daily tasks, organize priorities, update task status and provide wellness tips.

The experiment demonstrated how Large Language Models can be used to develop practical applications for everyday problem-solving. It also showed that advanced prompt designs provide more structured, relevant and personalized responses than basic prompts.

## 18. RESULT

Thus, the prompt-based Personal Productivity Assistant was successfully designed and demonstrated using ChatGPT and Python. The application generated organized task schedules, priority-based task lists and wellness suggestions through different prompting techniques.
