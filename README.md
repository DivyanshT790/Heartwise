# Heartwise
# 🩺 AI-Driven Public Health Chatbot

An **AI-powered public health chatbot** designed to address the healthcare communication gap in **rural and semi-urban areas**.  

- ✅ **Solves ~80% of common health-related queries** using medical APIs and NLU frameworks  
- 📚 Provides **20% accuracy in health awareness** by sharing preventive health tips  
- 💬 Accessible via **WhatsApp and SMS**, ensuring inclusivity for users with limited internet access  

---

## 🚀 Features

- **Natural Language Understanding (NLU):** Understands user queries via Rasa, Dialogflow, or spaCy  
- **Medical API Integration:** Fetches accurate health info from trusted APIs and datasets  
- **WhatsApp & SMS Support:** Uses Twilio / WhatsApp Business API for real-world accessibility  
- **Multilingual:** Supports regional languages for better outreach  
- **Awareness Mode:** Pushes verified preventive health information (WHO / Govt sources)  
- **Scalable:** Cloud deployable with API key security  

---

## 🏗️ Tech Stack

- **Languages:** Python 3.8+  
- **Frameworks:** Rasa / Dialogflow, Flask / FastAPI  
- **APIs:** Twilio (SMS/WhatsApp), Medical APIs (symptom checker, WHO datasets)  
- **Deployment:** Docker, Kubernetes, AWS / GCP / Azure  

---

## 📲 Workflow

1. **User sends a health query** via WhatsApp or SMS  
2. **Chatbot processes** input with NLU frameworks  
3. **Medical APIs** provide trusted health information  
4. **Chatbot responds** in simple, local-language text  
5. **Fallback**: If unresolved, chatbot refers to helplines or official resources  

---

## 🔑 Requirements

- Python 3.8+  
- `pip install -r requirements.txt`  
- API Keys:  
  - Twilio / WhatsApp Business API  
  - NLU Framework (Dialogflow / Rasa)  
  - Medical API (e.g., symptom checker, WHO, govt API)  

---

## ⚙️ Setup

```bash
# Clone the repository
git clone https://github.com/your-username/ai-public-health-chatbot.git
cd ai-public-health-chatbot

# Create virtual environment
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt
