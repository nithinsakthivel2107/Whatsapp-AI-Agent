# 🤖 WhatsApp AI Agent | n8n Automation

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google-Gemini_AI-4285F4?style=for-the-badge&logo=google&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Cloud_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Cloud](https://img.shields.io/badge/Deployment-Cloud-0078D4?style=for-the-badge)

## 📌 Project Overview

An AI-powered personal WhatsApp assistant built using n8n and Google Gemini AI, designed to automate everyday tasks through natural language conversations.

The project transforms WhatsApp into an intelligent personal productivity assistant capable of answering questions, searching the internet, sending emails, scheduling calendar events, generating downloadable documents, and maintaining conversational context.

Instead of switching between multiple applications, users can interact with different services directly through WhatsApp using simple text messages.

The workflow is hosted on n8n Cloud and integrates multiple APIs and AI tools to perform automated actions based on user requests.

---

## 🚀 Key Features

- **AI-Powered Conversations** — Generates intelligent responses using Google Gemini Flash Lite.
- **WhatsApp Integration** — Receives incoming messages and delivers automated responses through the WhatsApp Cloud API.
- **Internet Search** — Retrieves online information using Google Search through SerpAPI.
- **Email Automation** — Sends emails through Gmail using natural language instructions.
- **Calendar Management** — Creates events and schedules appointments in Google Calendar.
- **Document Generation** — Generates study materials, notes and downloadable text documents.
- **Conversational Memory** — Maintains conversation context using sender-specific session keys.
- **Intelligent Tool Selection** — Allows the AI agent to select appropriate tools based on user requests.
- **Cloud-Based Execution** — Runs on n8n Cloud without requiring a continuously running local computer.
- **Retry Mechanism** — Configured to retry AI agent execution in case of failures.
- **Execution Monitoring** — Supports workflow execution monitoring and debugging through the n8n dashboard.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini AI | Natural language processing and AI responses |
| Gemini Flash Lite Latest | Large language model |
| WhatsApp Cloud API | Receiving and sending WhatsApp messages |
| Meta for Developers | WhatsApp application and API configuration |
| SerpAPI | Google Search integration |
| Gmail API | Email automation |
| Google Calendar API | Event scheduling |
| JavaScript | Document processing and data transformation |
| JSON | Workflow configuration and portability |
| Simple Memory | Conversation context management |
| n8n Cloud | Cloud hosting and workflow execution |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[WhatsApp User] --> B[WhatsApp Trigger]
    B --> C{Text Message Exists?}
    C -->|Yes| D[AI Agent]
    C -->|No| X[No Further Processing]

    E[Google Gemini Flash Lite] --- D
    F[Simple Memory] --- D

    D <-->|Search| G[SerpAPI]
    D <-->|Schedule| H[Google Calendar]
    D <-->|Email| I[Gmail]
    D <-->|Generate Document| J[Create_document Sub-workflow]

    J --> K[JavaScript Processing]
    K --> L[Convert to Text File]
    L --> M[Send Document via WhatsApp]

    D --> N[Send WhatsApp Response]
    N --> A
    M --> A
```

---

## ⚙️ How It Works

### 1. WhatsApp Trigger

The workflow starts when an incoming WhatsApp message is received through the WhatsApp Cloud API.

The trigger captures the incoming message and sender information.

### 2. Message Validation

An IF node checks whether the incoming message contains text before forwarding it to the AI agent.

This prevents unsupported message types from being processed through the main text-based workflow.

### 3. AI Agent

The AI agent acts as the central decision-making component of the system.

It analyses the user's request, understands the intent and selects the appropriate connected tool when necessary.

### 4. Google Gemini Chat Model

The project uses the following cloud-based AI model:

```
models/gemini-flash-lite-latest
```

The model is responsible for understanding natural language, generating responses and supporting tool-based automation.

### 5. Simple Memory

The Simple Memory node maintains conversational context.

The sender's WhatsApp number is used as a session key to distinguish conversation sessions.

### 6. Tool Execution

Depending on the user's request, the AI agent can invoke:

- Google Search
- Gmail
- Google Calendar
- Document generation sub-workflow

### 7. WhatsApp Response

After processing the request, the generated response is delivered through WhatsApp.

---

## 📄 Document Generation Sub-workflow

The project includes a separate workflow named `Create_document`.

This modular workflow handles document generation independently from the main AI agent.

```mermaid
flowchart TD
    A[Main AI Agent] --> B[Execute Sub-workflow]
    B --> C[Receive Generated HTML Content]
    C --> D[JavaScript Code Node]
    D --> E[Clean and Convert HTML to Plain Text]
    E --> F[Convert to File]
    F --> G[Send Document via WhatsApp]
```

### Input Parameters

| Parameter | Description |
|---|---|
| filename | Name of the generated document |
| html_content | AI-generated document content |
| recipient_phone | WhatsApp number of the recipient |

### Document Processing

The JavaScript node performs the following operations:

- Removes HTML tags.
- Removes style and script blocks.
- Preserves readable line breaks.
- Converts HTML list elements into text bullet points.
- Decodes common HTML entities.
- Removes unnecessary blank lines.
- Produces clean plain-text content.

The processed content is converted into a `.txt` file and delivered directly through WhatsApp.

---

## 💬 Example Use Cases

### General AI Assistant

**User:** Explain supervised and unsupervised learning with examples.

**Action:** The AI agent generates an explanation using Google Gemini.

### Internet Search

**User:** What are the latest developments in artificial intelligence?

**Action:** The agent can use SerpAPI to retrieve online information and generate a response.

### Email Automation

**User:** Send an email to example@example.com requesting an internship opportunity.

**Action:** The agent generates the email content and invokes the Gmail tool.

### Calendar Scheduling

**User:** Schedule a project meeting tomorrow at 10 AM.

**Action:** The agent creates an event in Google Calendar.

The workflow uses the Asia/Kolkata time zone and defaults to a one-hour event duration when no duration is specified.

### Document Generation

**User:** Create detailed study notes on Python programming.

**Action:** The agent generates the content, executes the document sub-workflow and delivers a downloadable text file through WhatsApp.

### Context-Aware Conversations

**User:** Explain machine learning.

**User:** Give me an example of that.

**Action:** The agent uses conversation memory to understand the follow-up request.

---

## 📂 Repository Structure

```
whatsapp-ai-agent-n8n/
│
├── WhatsApp-Workflow-GitHub-Clean.json
├── Create_document.json
├── README.md
│
└── screenshots/
    ├── main-workflow.png
    ├── document-workflow.png
    ├── whatsapp-demo.png
    └── execution-history.png
```

| File | Description |
|---|---|
| WhatsApp-Workflow-GitHub-Clean.json | Main AI agent workflow |
| Create_document.json | Document generation sub-workflow |
| README.md | Project documentation |
| screenshots/ | Optional workflow screenshots and execution demonstrations |

---

## 📸 Project Screenshots

### Main WhatsApp AI Agent Workflow

![Main Workflow](screenshots/main-workflow.png)

### Document Generation Sub-workflow

![Document Workflow](screenshots/document-workflow.png)

### WhatsApp AI Agent in Action

![WhatsApp Demo](screenshots/whatsapp-demo1.png)
![WhatsApp Demo](screenshots/whatsapp-demo2.png)

### Execution History

![Execution History](screenshots/execution-history.png)

## 🔧 Installation and Setup

### Prerequisites

Before importing the workflows, ensure you have:

- An n8n Cloud account or self-hosted n8n instance
- A Meta for Developers account
- WhatsApp Business Platform access
- Google Gemini API credentials
- SerpAPI credentials
- Google Calendar credentials
- Gmail credentials

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/whatsapp-ai-agent-n8n.git
```

Alternatively, download the workflow JSON files directly from GitHub.

### Step 2: Import the Workflows

1. Open your n8n dashboard.
2. Create a new workflow.
3. Select the Import from File option.
4. Import the document generation workflow.
5. Save the document workflow.
6. Import the main WhatsApp workflow.

### Step 3: Configure WhatsApp Cloud API

1. Open Meta for Developers.
2. Create or configure a Meta application.
3. Set up WhatsApp Business Platform access.
4. Obtain the required WhatsApp API credentials.
5. Configure the WhatsApp Trigger and Send Message nodes in n8n.
6. Complete the required webhook configuration.

### Step 4: Configure Google Gemini

1. Obtain a Gemini API key from Google AI Studio.
2. Open the Google Gemini Chat Model node.
3. Create or select your Gemini credentials.
4. Select the Gemini Flash Lite Latest model.

### Step 5: Configure External Tools

Connect the required credentials for:

- SerpAPI
- Gmail
- Google Calendar

Select your own Google Calendar account in the Calendar node.

### Step 6: Connect the Sub-workflow

1. Open the main WhatsApp workflow.
2. Select the `Call 'Create_document'` tool node.
3. Choose the imported document generation workflow.
4. Verify the input parameter mappings.
5. Configure the WhatsApp credentials in the document workflow.

### Step 7: Configure the Recipient

Replace the placeholder WhatsApp Phone Number ID and recipient phone number with your own configuration.

For a dynamic multi-user assistant, configure the main response node to use the incoming sender's number:

```javascript
{{ $('WhatsApp Trigger').item.json.messages[0].from }}
```

### Step 8: Activate and Test

1. Save the workflows.
2. Activate or publish the main workflow.
3. Send a test message to the configured WhatsApp number.
4. Verify the response.
5. Check the execution history for errors.
6. Test each connected tool individually.

---

## 🔐 Security and Privacy

API keys, access tokens, OAuth credentials and personal account information should not be included in a public GitHub repository.

The public workflow exports should use placeholders wherever sensitive configuration is required.

Security considerations include:

- Store API credentials securely in n8n's credential manager.
- Never hardcode API keys or access tokens.
- Remove personal phone numbers and email addresses from public workflow exports.
- Avoid publishing sensitive execution data.
- Restrict access to email and calendar automation.
- Implement sender authentication or an allowlist before enabling public access.
- Introduce user confirmation before sensitive actions such as sending emails.
- Review API permissions and use the minimum required access.

Users must configure their own credentials before executing the workflows.

---

## ☁️ Cloud Deployment

The project is designed to run on n8n Cloud.

Cloud deployment provides:

- Remote workflow execution
- Webhook accessibility
- Centralised workflow management
- Execution history and monitoring
- Reduced dependency on local infrastructure

The assistant can operate without keeping the developer's personal computer switched on, provided the cloud instance, workflow and connected API services remain active.

---

## 📊 Execution Monitoring

The n8n execution dashboard can be used to monitor:

- Successful workflow executions
- Failed executions
- AI agent responses
- Tool execution results
- Document generation
- Node-level input and output
- Error messages and debugging information

This helps identify integration issues and improve workflow reliability.

---

## 📚 What I Learned

Through this project, I gained practical experience in:

- AI agent development
- Workflow automation using n8n
- Large language model integration
- Prompt engineering
- AI tool calling
- REST API integration
- Webhook-based communication
- OAuth and API credential configuration
- JavaScript data processing
- Modular workflow architecture
- Cloud-based deployment
- Workflow debugging and execution monitoring
- GitHub project documentation

---

## 🚧 Current Limitations

- The current workflow primarily processes text messages.
- Document generation currently supports plain-text files.
- External services require valid API credentials.
- API usage may be subject to rate limits and subscription costs.
- Simple Memory is not a persistent long-term memory database.
- Additional authentication and confirmation mechanisms are required for secure public deployment.

---

## 🔮 Future Enhancements

- [ ] PDF document generation
- [ ] Voice message recognition
- [ ] Image understanding and OCR integration
- [ ] Persistent conversation memory
- [ ] Database integration
- [ ] User authentication and access control
- [ ] Confirmation before sensitive actions
- [ ] Multi-language support
- [ ] Automated daily reminders
- [ ] Advanced error handling
- [ ] Analytics and monitoring dashboard
- [ ] Docker-based self-hosted deployment

---

## 🤝 Contributing

Suggestions, feedback and improvements are welcome.

If you would like to contribute, feel free to fork the repository, create a feature branch and submit a pull request.

---

## 👨‍💻 Author

**Nithin Sakthivel**

Second-Year Computer Science and Engineering Student  
Saranathan College of Engineering, Tiruchirappalli, India

Passionate about programming, AI agents, workflow automation and artificial intelligence. Currently exploring AI/ML, software development, cybersecurity and ethical hacking through hands-on projects and continuous learning.

---

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a star.

**Built with curiosity, continuous learning and a passion for technology.**
