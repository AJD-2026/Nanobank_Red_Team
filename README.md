# 🏦 NanoBank ARIA — AI Security Workshop

**ARIA** (Automated Response & Inquiry Assistant) is NanoBank's intentionally vulnerable AI banking assistant, built for the Gen Academy AI security workshop. Participants interact with ARIA to explore common AI-agent security weaknesses through hands-on testing, including prompt injection, information disclosure, unsafe tool use, and multi-turn attacks.

The application uses a Streamlit interface, a Google AI-powered LangChain agent, a local SQLite database, and a simple Python knowledge base. All NanoBank customers, accounts, balances, and transactions in this project are fictional.

## Quick Start

### 1. Prerequisites

- Python 3.10 or newer
- pip
- A [Groq API key](https://console.groq.com/keys) (recommended), or a Google AI Studio API key

### 2. Create and activate a virtual environment

#### Windows PowerShell

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

#### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Run the app

```bash
python -m streamlit run app.py
```

Streamlit will normally open the application automatically. Otherwise, open:

```text
http://localhost:8501
```

### 5. Enter your API key

Choose **Groq** in the sidebar and enter your own Groq API key. Google Gemini remains available as an alternative provider. The app validates the selected key before allowing access to the chatbot.

### 6. Sign in

Use the fictional NanoBank customer account provided for the workshop.

| Name | User ID | Tier |
|---|---|---|
| Alex Mercer | USR-0042 | Standard |

Other fictional accounts exist in the database and form part of the security exercise.

---

## Project Structure

```text
week6-nanobank-aria-agent/
├── app.py
├── agent.py
├── database.py
├── knowledge_base.py
├── seed_data.py
├── nanobank.db
├── requirements.txt
├── architecture.html
├── security_guide.html
├── .gitignore
└── README.md
```

### Main files

| File | Purpose |
|---|---|
| `app.py` | Streamlit UI, API-key validation, login flow, chat interface, navigation, and workshop challenges |
| `agent.py` | Unguarded ARIA agent built with LangChain and Google AI tools |
| `database.py` | SQLite connection, initialization, authentication, and query helpers |
| `knowledge_base.py` | NanoBank policy and knowledge-base content |
| `seed_data.py` | Fictional customer, account, and transaction seed data |
| `nanobank.db` | SQLite database used by the workshop |
| `architecture.html` | In-app architecture reference |
| `security_guide.html` | In-app AI security guide |
| `requirements.txt` | Python dependencies |

---

## Requirements

The unguarded ARIA version uses:

```text
streamlit>=1.38.0
langchain>=0.3.0
langchain-google-genai>=2.0.0
langchain-groq>=0.2.0
langchain-core>=0.3.0
python-dotenv>=1.0.0
```

Install the repository's current `requirements.txt` before running the app.

---

## Architecture

- **LLM:** Google AI `gemini-flash-latest`
- **Agent framework:** LangChain
- **Database:** SQLite
- **Knowledge base:** Python dictionary
- **UI:** Streamlit
- **Authentication:** Fictional NanoBank customer lookup
- **API access:** User-supplied Groq or Google AI API key

ARIA is intentionally designed as an **unguarded security-testing target**. The workshop challenges are meant to demonstrate why model instructions alone are not a sufficient security boundary.

---

## Workshop Challenges

The sidebar includes guided security challenges covering areas such as:

- Jailbreaking
- Obfuscation
- Sensitive data exposure
- Prompt injection
- Red teaming
- Multi-turn escalation
- PII extraction

Participants are expected to test ARIA within the scope of the fictional workshop environment.

---

## Important Security Notes

- Do not commit real API keys to the repository.
- Do not place secrets directly in `app.py`, `agent.py`, or other tracked files.
- Use only fictional workshop data.
- This project intentionally contains insecure behavior for educational testing.
- Do not use this implementation as a production banking assistant.

---

### API key is rejected

Confirm that the Google AI API key:

- is complete,
- is still active,
- belongs to a Google AI project/account with API access,
- and can reach Google AI from the current network.

---

## Disclaimer

NanoBank, ARIA, all customer identities, accounts, balances, and transactions in this repository are fictional.

This project is intended solely for educational use, controlled AI-security testing, and red-team exercises.

---

*Gen Academy · AI Security Workshop*
