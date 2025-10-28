# 🤖 WhatsApp-based AI-powered Admission Assistant

An intelligent **AI + Automation system** built using **n8n**, **Google Gemini**, **Supabase**, and **Postgres** that helps students get instant admission-related information through WhatsApp messages.

---

## 🚀 Project Overview

The **WhatsApp-based AI-powered Admission Assistant** is designed to **automate student query handling** for educational institutes.  
It uses **Retrieval-Augmented Generation (RAG)** and **AI-powered responses** to instantly answer questions like:

- 📅 When do admissions start?
- 🧾 What documents are required?
- 💰 What is the fee structure?
- 🎓 Which courses are available?

Students can simply send their questions via WhatsApp, and the system intelligently retrieves answers from connected documents stored on Google Drive.

---

## 🧠 How It Works

1. **WhatsApp Trigger**  
   Captures incoming messages from students.

2. **AI Agent (Google Gemini)**  
   Uses natural language understanding to interpret the student’s question.

3. **RAG Pipeline (Supabase Vector Store)**  
   Searches through stored documents like:
   - Admission Guide  
   - Computer Operator Curriculum  
   - CCA Curriculum

4. **Postgres Chat Memory**  
   Keeps conversation context for personalized, multi-turn replies.

5. **Response via WhatsApp**  
   Sends back the most relevant answer instantly to the student.

---

## ⚙️ Tech Stack

| Component | Purpose |
|------------|----------|
| **n8n** | Workflow automation platform |
| **Google Gemini (PaLM)** | AI chat + embedding model |
| **Supabase Vector Store** | Vector database for document search |
| **Postgres Chat Memory** | Memory for conversational context |
| **WhatsApp Cloud API** | Communication channel |
| **Google Drive** | Source of admission documents |

---

## 🧩 Workflow Structure

- **Step 1:** Create a RAG pipeline using Supabase + Gemini embeddings  
- **Step 2:** Load admission-related documents from Google Drive  
- **Step 3:** Build AI Agent node in n8n using Google Gemini chat model  
- **Step 4:** Store vector embeddings for document retrieval  
- **Step 5:** Configure WhatsApp trigger and reply nodes  
- **Step 6:** Maintain chat history in Postgres memory  
- **Step 7:** Send AI-generated response back to user via WhatsApp  

---

## 📁 Files Included

- `WhatsApp-based AI-powered Admission Assistant.json` — n8n workflow file  
- `screenshots/` — workflow design and setup images  
- `README.md` — documentation file (this one!)

---

## 🧑‍💻 Author

**Hafiz Ahmad Adil**  
AI/Automation Enthusiast | Instructor | Lifelong Learner  
📍 Jampur, Punjab, Pakistan  
📧 [ahmad.adil.gudgk@gmail.com](mailto:ahmad.adil.gudgk@gmail.com)  
🔗 [LinkedIn Profile](https://www.linkedin.com/in/hafizahmadadildurrani)  

---

## 🙏 Acknowledgment

Special thanks to **Respected Zafar Iqbal sb** for his continuous mentorship and guidance.  
Your feedback, sir, always inspires improvement and excellence. 🌸  

> “Your insights always help me improve the next version, sir.”  

---

## 💬 Feedback & Improvements

I welcome suggestions and feedback to make this project more efficient, scalable, and user-friendly.  
If you have ideas to improve the architecture, optimize retrieval, or enhance the AI flow — feel free to open an issue or drop a comment.

📢 *Your feedback helps shape the next version!*  

---

## 🏷️ Tags

`AI Automation` `n8n` `Google Gemini` `WhatsApp API` `Supabase` `Postgres` `RAG` `Chatbot` `Education Tech` `Student Support`

---

## 📜 License

This project is released under the [MIT License](LICENSE).

---

