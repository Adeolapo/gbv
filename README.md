# GBV Support Platform: Trauma-Informed AI Assistance

### 🕊️ Project Description

This platform is a secure, trauma-informed digital space designed to support survivors of Gender-Based Violence (GBV). It provides an empathetic AI assistant that offers immediate validation and resources without compromising privacy. The system also features a real-time **Volunteer Registry** and an **SOS Trigger** that uses geolocation to identify nearby help within a 5km radius.

**Core Principles:**

* **Privacy First:** Chat histories are stored only on the user's local device; the backend does not persist sensitive conversations.
* **Validation:** Every AI interaction begins with validating the user's courage.
* **Rapid Response:** One-tap SOS functionality connecting survivors to Nigeria’s emergency lines and local volunteers.

---

### 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React.js, Axios, CSS Modules |
| **Backend** | FastAPI (Python), Uvicorn |
| **AI Engine** | Google Gemini 2.0 Flash SDK |
| **Tunneling** | Ngrok (for local-to-web testing) |
| **Storage** | Local JSON (Volunteer Registry) |
| **Protocols** | REST API, Haversine Distance Algorithm |

---

### 🚀 Installation & Run Instructions

#### 1. Backend Setup (Colab/Python)

1. Open the backend script in Google Colab or a local Python environment.
2. Install dependencies:
```bash
pip install google-genai fastapi uvicorn pyngrok nest-asyncio

```


3. Add your Gemini API Key to your environment secrets as `gender_based_viole`.
4. Run the script to generate the **Ngrok Public URL**.

#### 2. Frontend Setup (React)

1. Clone the repository and navigate to the folder:
```bash
git clone [your-repo-link]
cd frontend

```


2. Install dependencies:
```bash
npm install

```


3. In `apiService.js`, replace `BASE_URL` with your Ngrok Public URL.
4. Start the development server:
```bash
npm start

```



---

### 🤖 How We Used AI

We integrated **Gemini 2.0 Flash** as the core intelligence of the platform. Rather than a standard chatbot, we used **System Instructions** to enforce a "Trauma-Informed Logic" layer:

* **Persona Shaping:** We programmed the AI to prioritize empathy and non-judgmental language over information density.
* **Safety Guardrails:** The AI is instructed to detect danger keywords and immediately provide the Nigerian emergency contacts (112 and 0800 002 2222).
* **Privacy-Centric Context:** The AI processes conversation history sent from the frontend to maintain context, but the backend is designed to "forget" the interaction the moment the response is sent.

---

### 👥 Team Members

* **Oladipo Joseph** – Backend Development, AI Integration & Logic
* **Oluwasemilore Tolu** – Research & Technical Support
* **Chidebere Ameachi** - UI/UX designer

---

### 🛡️ Safety Warning

*This tool is an MVP (Minimum Viable Product). In life-threatening situations, always contact emergency services directly via 112.*

---
