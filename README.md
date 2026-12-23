# 🚀 GenAI Full Stack Application

> Building intelligent applications using React, Node.js, SQL, LangChain, and LangGraph.

## 📌 Overview

This project is a full-stack Generative AI application that combines modern web development technologies with AI-powered workflows.

The application uses React for the frontend, Node.js and JavaScript for backend development, and an SQL database for structured data management.

For AI orchestration, it uses **LangChain and LangGraph** to build structured LLM-powered workflows and intelligent application logic.

The goal is to develop a scalable, modular, and user-friendly GenAI application while exploring real-world AI engineering concepts.

## 🛠️ Technology Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3

### Backend
- Node.js
- JavaScript
- REST API

### Database
- SQL Database
- Relational Data Management
- SQL Queries

### Generative AI & AI Orchestration
- LangChain
- LangGraph
- Large Language Models (LLMs)
- AI Workflow Orchestration

### Development Tools
- Visual Studio Code
- Git
- GitHub
- npm

## 🏗️ Application Architecture

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Node.js Backend]
    C --> D[AI Service Layer]
    D --> E[LangChain]
    E --> F[LangGraph]
    F --> G[Large Language Model]
    C --> H[(SQL Database)]
    G --> D
    D --> C
    C --> B
    B --> A
```

## ✨ Key Technologies Explained

**React.js**

Builds the interactive user interface and manages frontend components.

**Node.js**

Handles backend logic, API requests, and communication between application components.

**SQL Database**

Manages structured application data and supports data retrieval and storage.

**LangChain**

Provides components and integrations for building applications powered by Large Language Models.

**LangGraph**

Enables stateful, multi-step AI workflows through graph-based orchestration.

## 📂 Project Structure

```text
genai-fullstack-project/
│
├── services/
│   └── api/
│       └── Backend API service
│
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- SQL Database
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/Abhishek1-ab/genai-fullstack-project.git
```

### 2. Navigate to the Project

```bash
cd genai-fullstack-project
```

### 3. Install Dependencies

Navigate to the relevant frontend and backend directories and install dependencies:

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the appropriate service directory.

Example:

```env
PORT=5000
DATABASE_URL=your_database_connection
LLM_API_KEY=your_api_key
```

Replace the example variables with the actual configuration required by the application.

### 5. Run the Application

Use the npm scripts defined in the respective `package.json` files to start the frontend and backend.

## 🔐 Security

- Store API keys in environment variables.
- Never commit `.env` files.
- Keep database credentials private.
- Validate incoming API requests.

## 🎯 Learning Objectives

- Full-stack application development
- Backend API development with Node.js
- SQL database integration
- Generative AI application development
- LLM integration using LangChain
- Stateful AI workflow orchestration using LangGraph
- Building scalable AI-powered applications

## 🚀 Future Enhancements

- Advanced AI agent workflows
- Retrieval-Augmented Generation (RAG)
- User authentication and authorization
- Improved database architecture
- AI response streaming
- Cloud deployment
- Automated testing

## 👨‍💻 Author

**Abhishek Sarmah**

Aspiring AI/ML & Generative AI Engineer

GitHub: [Abhishek1-ab](https://github.com/Abhishek1-ab)

Project Repository: [GenAI Full Stack Project](https://github.com/Abhishek1-ab/genai-fullstack-project)

---

⭐ If you find this project interesting, consider giving the repository a star!

