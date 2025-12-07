# 📊 Data Notebook
**Powered by CrewAI + OpenAI**

🌐 **[View Live Application](https://crewai-data-notebook.vercel.app/)**

> **Transform your data into insights instantly. Upload CSVs, connect SQL tables, and get AI-generated analyses with SQL queries and narrative insights—powered by a multi-agent CrewAI workflow.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![CrewAI](https://img.shields.io/badge/CrewAI-Multi_Agent-purple.svg)](https://crewai.io/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)

---

## ✨ What It Does

Data Notebook is an intelligent data analysis platform that uses a **multi-agent CrewAI workflow** to:

1. **Load Your Data** — Upload CSVs or connect to SQL tables in seconds
2. **Profile Schemas** — Automatically detect columns, types, and data patterns
3. **Generate SQL** — Create optimized queries to answer your questions
4. **Write Insights** — Transform raw results into narrative business insights

All in a beautiful single-page interface with real-time agent visualization.

---

## 🎯 Core Features

### 🤖 **AI-Powered Analysis**
- **CrewAI Multi-Agent System** — Three specialized agents working in sequence
- **OpenAI GPT-4.1-mini** — Latest model for intelligent, accurate analysis
- **Natural Language Queries** — Ask questions like "What's the average order value by region?"
- **SQL Generation** — Automatic query creation with syntax highlighting

### 📊 **Rich Data Visualization**
- **Interactive Results** — Expandable sections for SQL, tables, and insights
- **Data Charts** — Bar, line, and pie charts using Recharts
- **Schema Profiling** — Column types, sample values, and data quality indicators
- **Export Options** — Download results as CSV, JSON, or TXT

### 🎨 **Modern UI/UX (2025 Standards)**
- **Single-Page Architecture** — Smooth state-driven transitions, no page reloads
- **Dark/Light Mode** — Beautiful theme with toggle support
- **Mobile-First** — Responsive design with 44px+ touch targets
- **Agent Pipeline** — Animated visualization of CrewAI agents at work
- **Toast Notifications** — Real-time feedback for all interactions

### 📱 **Full Feature Set**
| Feature | Description |
|---------|-------------|
| 📤 **CSV Upload** | Drag-drop with preview, column detection, and type inference |
| 🗄️ **SQL Connection** | Browse tables, view schemas, and select data sources |
| 💡 **Smart Suggestions** | Context-aware query suggestions based on your data |
| 🔄 **Session Context** | Query history with refine and clear options |
| ⏱️ **Streaming Responses** | Typewriter effect for AI-generated text |
| 📈 **Data Charts** | Interactive visualizations with multiple chart types |
| 📥 **Export Results** | One-click export to CSV, JSON, or plain text |
| 🔌 **Database Status** | Real-time connectivity indicators for Supabase & Redis |
| 🎯 **Rate Limiting** | Built-in protection (10 requests per 60 seconds) |
| 📱 **Mobile Navigation** | Bottom nav bar + hamburger menu for mobile |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Beautiful component library |
| **Recharts** | Interactive data visualization |
| **Lucide Icons** | Modern icon set |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **CrewAI** | Multi-agent AI orchestration |
| **OpenAI GPT-4.1-mini** | Intelligent analysis engine |
| **Pydantic v2** | Data validation |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence (schema: `marketintel`) |
| **Upstash Redis** | Job queue & caching (prefix: `marketintel`) |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API (railpack builder) |

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                      USER INPUT                             │
│           CSV Upload / SQL Table + Natural Language Query   │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   CREWAI WORKFLOW                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Data       │  │    SQL       │  │   Insight    │      │
│  │   Loader     │──│   Runner     │──│   Writer     │      │
│  │  (Profile)   │  │  (Execute)   │  │  (Analyze)   │      │
│  └──────────────┘  └──────────────┘  └──────┬───────┘      │
│         │                │                   │              │
│         ▼                ▼                   ▼              │
│    Schema Info      SQL Query          Narrative            │
│    + Columns        + Results          Insights             │
└─────────────────────────────────────────────┼───────────────┘
                                              │
                                              ▼
┌─────────────────────────────────────────────────────────────┐
│                         OUTPUT                              │
│  • AI-Generated Insights (narrative summary)                │
│  • SQL Query (syntax highlighted, copyable)                 │
│  • Results Table (interactive, exportable)                  │
│  • Statistics (counts, averages, totals)                    │
│  • Data Charts (bar, line, pie)                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📖 User Guide

### Getting Started

1. **Select Data Source** — Upload a CSV or connect to a SQL table
2. **Ask a Question** — Natural language query like "Show me sales by region"
3. **Watch the Agents** — See Data Loader → SQL Runner → Insight Writer in action
4. **Explore Results** — View insights, SQL, tables, and charts
5. **Export or Refine** — Download results or ask follow-up questions

### Understanding the Agents

| Agent | Role | What It Does |
|-------|------|--------------|
| **Data Loader** | Schema Specialist | Profiles your data structure, columns, and types |
| **SQL Runner** | Query Architect | Generates and executes SQL to answer your question |
| **Insight Writer** | Business Analyst | Transforms results into narrative insights |

### Pro Tips

- **Be specific** with questions for more accurate SQL generation
- **Use suggestions** to get started quickly with common queries
- **Check the SQL** to understand how the analysis was performed
- **Export charts** for reports and presentations
- **Clear session** to start fresh with a new analysis

---

## 🛡️ Security

- ✅ Service role keys never exposed to frontend
- ✅ API rate limiting (10 requests/minute)
- ✅ Schema isolation for multi-tenant setups
- ✅ Environment variables for all secrets
- ✅ Input validation with Pydantic
- ✅ CORS protection on all endpoints

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface (default)
- 🌙 **Dark Mode** — Easy on the eyes for extended use
- Toggle via the sun/moon icon in the header

### Analysis Options
- **CSV Upload** — Drag-drop with automatic schema detection
- **SQL Tables** — Direct connection to Supabase tables
- **Smart Suggestions** — Pre-built queries based on data type

---

## 👨‍💻 Creator

**Derril Filemon**

[![GitHub](https://img.shields.io/badge/GitHub-derril--tech-181717?style=flat&logo=github)](https://github.com/derril-tech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Derril_Filemon-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/derril-filemon-a31715319)

This project demonstrates proficiency in:
- 🤖 **AI/ML Integration** — CrewAI multi-agent workflows, OpenAI GPT-4.1-mini
- ⚛️ **Modern React** — Next.js 16, React 19.2, App Router, TypeScript
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic v2
- 🎨 **UI/UX Design** — Responsive design, animations, accessibility, theming
- 💾 **Data Engineering** — Supabase PostgreSQL, Redis caching, schema design
- ☁️ **Cloud Architecture** — Railway, Vercel, multi-tenant isolation
- 🔧 **DevOps** — CI/CD, environment management, monorepo structure

---

## 🙏 Acknowledgments

- **[CrewAI](https://crewai.io/)** — Multi-agent AI orchestration framework
- **[OpenAI](https://openai.com/)** — GPT-4.1-mini language model
- **[Supabase](https://supabase.com/)** — PostgreSQL database & auth
- **[Upstash](https://upstash.com/)** — Serverless Redis
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful React components
- **[Recharts](https://recharts.org/)** — Data visualization library

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">


[Live Demo](https://crewai-data-notebook.vercel.app/) 
Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
