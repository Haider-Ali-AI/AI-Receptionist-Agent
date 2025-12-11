# Receptionist Agent

## Problem Statement

Managing patient appointments, information requests, and scheduling for medical clinics can be time-consuming and error-prone when handled manually. Patients often face delays, miscommunication, or incomplete information when trying to book, reschedule, or cancel appointments. There is a need for a friendly, automated solution that can handle these interactions efficiently and naturally.

## Solution: Receptionist Agent

The **Receptionist Agent** is a virtual assistant. It automates appointment booking, information requests, and scheduling tasks through natural, conversational interactions. The agent leverages AI and integrations with Google Calendar, Google Sheets, and internet search to provide a seamless experience for both patients and clinic staff.

### Key Features

- **Conversational AI:** Engages users in a friendly, professional manner to understand their needs and guide them step by step.
- **Appointment Management:** Books, checks availability, and cancels appointments using Google Calendar.
- **User Data Handling:** Retrieves and stores patient information securely in Google Sheets.
- **Knowledge Base:** Answers general queries about the clinic, doctor, and services.
- **Reminders & Feedback:** Sends reminders and collects feedback via WhatsApp or SMS.
- **Internet Search:** Provides general public information when needed.
- **Contextual Memory:** Remembers user sessions for a personalized experience.

## How It Works

1. **User Interaction:** Patients interact with the agent via supported channels (e.g., WhatsApp).
2. **Intent Analysis:** The agent analyzes the user's message to determine their goal (e.g., book, cancel, or inquire).
3. **Step-by-Step Guidance:** The agent asks for missing information only when needed, checks availability, and confirms actions.
4. **Integration:** Uses Google Calendar for scheduling, Google Sheets for user data, and internet search for general queries.
5. **Confirmation:** Always confirms actions and suggests alternatives if something is unavailable.

## How to Use

1. **Setup Credentials:**  
   - Ensure API keys for Google Gemini, Groq, and Google services are set in the `.env` file.
   - Configure Google Calendar and Google Sheets access as per your clinic's accounts.

2. **Configure n8n Workflow:**  
   - Import the [`Receptionist_Agent.json`](Receptionist_Agent.json) workflow into your n8n instance.
   - Set up the required credentials in n8n for Google APIs and WhatsApp integration.

3. **Connect Communication Channel:**  
   - Set up the webhook and WhatsApp nodes as per your deployment needs.

4. **Start the Agent:**  
   - Activate the workflow in n8n.
   - Patients can now interact with the agent to book, cancel, or inquire about appointments.

## Customization

- Update the system prompt in the workflow to reflect your clinic's specific requirements.
- Modify Google Sheets schema or calendar settings as needed.

## Files

- [`Receptionist_Agent.json`](Receptionist_Agent.json): n8n workflow definition for the Receptionist Agent.
- `.env`: API keys and environment variables (do not share publicly).

---

**Note:** This project is designed for use with [n8n](https://n8n.io/), an open-source workflow automation tool. Ensure all integrations and credentials are set up securely.