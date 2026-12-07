# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Date:
# Register no.
# Aim: To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

# Explanation: 
Prompt:
"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."
Procedure:
1. Define the core requirements of a personal productivity assistant.
2. Identify and construct appropriate prompts for each task using an LLM (e.g., ChatGPT).
3. Simulate natural user interaction through a simple interface or command-line system.
4. Collect feedback or inputs from users and adapt responses accordingly.
5. (Optional) Integrate basic memory to simulate preference adaptation.
EXPECTED OUTPUT: - (attached the drive link)
Output (Example Response by LLM):
Personal Productivity Assistant Features:
1. Daily Task Manager:
o Accept tasks via natural language (e.g., "Remind me to call mom at 6 PM").
o Organize tasks by priority and deadline.
o Provide daily summaries and pending items.
2. Smart Scheduler:
o Schedule events and set reminders using contextual understanding.
o Notify user of overlapping appointments or free time slots.
3. Wellness Tips Generator:
o Suggest daily wellness advice (hydration, exercise, screen-time breaks).
o Adapt suggestions based on past user preferences and responses.


## **2. AI Tools Required**

- ChatGPT – for prompt creation and response generation.
- Python – for developing a simple command-line interface (optional).
- Google Colab or VS Code – for executing the application.


## **4. Procedure**

### **Step 1: Define the Core Requirements**

The personal productivity assistant should support the following requirements:

| Requirement           | Description                               |
| --------------------- | ----------------------------------------- |
| Task Management       | Add, organise, and track daily tasks      |
| Priority Management   | Classify tasks as High, Medium, or Low    |
| Reminder Scheduling   | Identify reminder dates and times         |
| Smart Scheduling      | Detect overlapping activities             |
| Wellness Suggestions  | Generate daily wellness tips              |
| General Queries       | Answer everyday questions                 |
| Preference Adaptation | Adjust suggestions based on user feedback |

### **Step 2: Construct Prompts Using ChatGPT**

Different prompt designs are created to demonstrate how prompt quality improves the generated responses.

**Prompt 1: Simple Prompt**

Help me organise my daily tasks.

**Expected Output:**

- Complete assignments.
- Study programming.
- Revise college subjects.
- Take regular breaks.
- Review completed tasks.

**Prompt 2: Context-Based Prompt**

I am a college student with classes, assignments, and programming practice. Help me organise my daily activities and balance my academic work with personal time.

**Expected Output:**

| Time              | Activity             |
| ----------------- | -------------------- |
| 7:00 AM           | Morning routine      |
| 9:00 AM – 4:00 PM | College activities   |
| 5:00 PM           | Complete assignments |
| 6:00 PM           | Programming practice |
| 7:00 PM           | Revision             |
| 8:00 PM           | Personal time        |

**Prompt 3: Role-Based Prompt**

Act as a professional personal productivity assistant. Help me organise my daily tasks, assign priorities, schedule reminders, and suggest ways to improve my productivity. Present the tasks in a clear table with priority levels and deadlines.

**Expected Output:**

| Task                     | Priority | Deadline  |
| ------------------------ | -------- | --------- |
| Complete assignment      | High     | Today     |
| Practise Python          | Medium   | Today     |
| Revise subject notes     | High     | Tomorrow  |
| Organise study materials | Low      | This week |

**Prompt 4: Constraint-Based Prompt**

Act as a smart productivity assistant. Create a daily schedule based on the following conditions:

1. Include academic activities and personal time.
2. Give priority to urgent assignments.
3. Include short breaks between study sessions.
4. Avoid overlapping activities.
5. Keep the schedule realistic and simple.
6. Present the final schedule in a table.

**Expected Output:**

| Time              | Activity             | Priority |
| ----------------- | -------------------- | -------- |
| 5:00 PM – 6:00 PM | Assignment work      | High     |
| 6:00 PM – 6:15 PM | Break                | —        |
| 6:15 PM – 7:00 PM | Programming practice | Medium   |
| 7:00 PM – 7:30 PM | Personal time        | —        |
| 7:30 PM – 8:00 PM | Subject revision     | High     |

### **Step 3: Design Prompts for Individual Features**

**A. Daily Task Manager**

Act as a daily task manager. Organise the following tasks according to priority and deadline. Identify urgent and pending tasks and provide a daily summary.

Tasks:

- Complete software engineering assignment.
- Practise Python programming.
- Prepare for the upcoming examination.
- Organise project documentation.

**Expected Output:**

- High Priority: Complete software engineering assignment.
- High Priority: Prepare for the upcoming examination.
- Medium Priority: Practise Python programming.
- Low Priority: Organise project documentation.

**B. Smart Scheduler**

Act as a smart scheduling assistant. Help me organise my appointments and study activities. Identify overlapping schedules and suggest suitable free time slots.

My activities:

- College: 9 AM to 4 PM.
- Assignment work: 5 PM to 6 PM.
- Programming practice: 6 PM to 7 PM.
- Revision: 7:30 PM to 8:30 PM.

**Expected Output:**

The schedule contains no overlapping activities. A free time slot is available between 7 PM and 7:30 PM.

**C. Wellness Tips Generator**

Act as a wellness assistant. Suggest five simple daily wellness tips for a college student who spends considerable time studying and using a computer. Include hydration, physical activity, screen breaks, and sufficient rest.

**Expected Output:**

1. Drink water regularly throughout the day.
2. Take short breaks between study sessions.
3. Include light physical activity in your daily routine.
4. Avoid continuous screen usage.
5. Maintain a consistent sleep schedule.

### **Step 4: Simulate Natural User Interaction**

The application should understand natural-language requests and generate appropriate responses.

**Example Interaction 1:**

**USER**

Remind me to complete my Python assignment by 6 PM.

**AI ASSISTANT**

Your task has been identified:

- Task: Complete Python assignment
- Deadline: 6 PM
- Priority: High

**Example Interaction 2:**

**USER**

Suggest a wellness tip for today.

**AI ASSISTANT**

Take short breaks between study sessions. Step away from your screen, stretch gently, and drink some water.

**Example Interaction 3:**

**USER**

What tasks should I complete first?

**AI ASSISTANT**

Start with your high-priority tasks and assignments with the closest deadlines. Then continue with programming practice and revision.

### **Step 5: Collect Feedback and Adapt Responses**

The assistant collects user feedback and adjusts future suggestions according to the preferences provided.

**Example:**

User feedback: "I prefer studying in the evening."

Updated assistant response: "I will prioritise evening study sessions when suggesting your daily schedule."

Another example:

User feedback: "I prefer short breaks after every study session."

Updated assistant response: "I will include short breaks between your study activities."

### **Step 6: Optional Basic Memory**

Basic memory can be simulated by maintaining a list of user preferences.

Example:

| User Preference       | Stored Information        |
| --------------------- | ------------------------- |
| Preferred study time  | Evening                   |
| Break preference      | Short breaks              |
| Main activity         | Programming practice      |
| Scheduling preference | High-priority tasks first |

This information can be included in future prompts so the assistant can provide more relevant suggestions.

## **5. Expected Output**

**Personal Productivity Assistant Features**

1\. **Daily Task Manager**

- Accepts tasks using natural language.
- Organises tasks by priority and deadline.
- Provides daily summaries and pending tasks.

2\. **Smart Scheduler**

- Helps schedule daily activities.
- Identifies overlapping appointments.
- Suggests available time slots.

3\. **Wellness Tips Generator**

- Suggests hydration and physical activity.
- Recommends screen-time breaks.
- Adapts suggestions based on user preferences.

4\. **Preference Adaptation**

- Collects user feedback.
- Maintains basic preference information.
- Generates personalised responses using stored preferences.

## **6. Result**

A prompt-based Personal Productivity Assistant was designed using ChatGPT. Different prompt techniques, including simple, context-based, role-based, and constraint-based prompting, were implemented to organise daily tasks, schedule activities, and generate wellness suggestions.

## **7. Conclusion**

This experiment demonstrates how prompt engineering can be used to develop an AI-powered personal productivity assistant. The progression from simple prompts to advanced prompts improves the relevance, clarity, and structure of AI-generated responses. The application also demonstrates how natural-language interaction, user feedback, and basic memory can help create a more adaptable productivity assistant.


# Result: 
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
 Understand how to tailor LLM prompts to real-life applications.
 Foster creativity by designing features suited to their personal or academic lives.
 Learn prompt engineering techniques for optimal interaction with AI tools.
 Experience the versatility and utility of generative AI in solving everyday problems.
