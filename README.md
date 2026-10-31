# 🧪 Biosafety Audit & Compliance Platform

[![React](https://img.shields.io/badge/Frontend-React%2018-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Bundler-Vite-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/Styling-Tailwind%20CSS-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Recharts](https://img.shields.io/badge/Analytics-Recharts-22b5bf)](https://recharts.org/)
[![AI Assistant](https://img.shields.io/badge/AI-OpenRouter%20API-FF6F00)](https://openrouter.ai/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An enterprise-ready **Biosafety Audit & Laboratory Compliance Platform** engineered to streamline the inspection, monitoring, and regulatory reporting of laboratory biosafety practices. Featuring high-density telemetry dashboards, real-time safety KPI tracking, automated PDF audit reporting, and an integrated AI biosafety advisor powered by OpenRouter.

---

## 📌 Table of Contents

- [System Architecture](#-system-architecture)
- [Key Features](#-key-features)
- [Component Hierarchy & Data Flow](#-component-hierarchy--data-flow)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation & Setup](#installation--setup)
  - [Environment Configuration](#environment-configuration)
  - [Available Scripts](#available-scripts)
- [Demo Credentials](#-demo-credentials)
- [AI Assistant & API Integration](#-ai-assistant--api-integration)
- [Author & License](#-author--license)

---

## 🏛️ System Architecture

```mermaid
graph TD
    USER[Lab Auditor / Safety Officer]
    LOGIN[Authentication Gateway: Session State]
    ROUTER[React Router v7: Navigation Controller]
    DASH[Core Dashboard: Real-Time Safety Metrics]
    CHARTS[Recharts Engine: Trend & Compliance Gauges]
    INSPECT[Inspection & Equipment Inventory Manager]
    INCIDENT[Incident Logging & Severity Classifier]
    REPORT[PDF Exporter: html2canvas + jsPDF]
    AI_BOT[AI Biosafety Advisor: Chatbot.jsx]
    OPENROUTER[OpenRouter AI API: Cloud LLM Endpoint]

    USER --> LOGIN
    LOGIN --> ROUTER
    ROUTER --> DASH
    ROUTER --> INSPECT
    ROUTER --> INCIDENT
    DASH --> CHARTS
    INSPECT --> REPORT
    INCIDENT --> REPORT
    USER <--> AI_BOT
    AI_BOT <-->|Encrypted REST / TLS| OPENROUTER
```

---

## 🌟 Key Features

- **📊 High-Density Analytics Dashboard**:
  - Live laboratory compliance gauges, inspection pass rates, incident severity trends, and equipment lifecycle tracking.
  - Interactive multi-axis charts powered by Recharts with dynamic date-range filters.
- **🧪 Laboratory & Equipment Management**:
  - Track containment levels (BSL-1 through BSL-4), autoclaves, biosafety cabinets (Class I/II/III), and chemical fume hoods.
  - Automated maintenance schedules and calibration alerts.
- **✅ Digital Inspection Protocols**:
  - Pre-configured checklist forms covering personal protective equipment (PPE), waste disposal, decontamination, and signage compliance.
- **⚠️ Incident Triage & Emergency Logging**:
  - Severity classification (Minor, Moderate, Critical) with root-cause analysis logging and remediation workflows.
- **📄 Client-Side PDF Audit Report Generation**:
  - Exports comprehensive, high-resolution audit reports using `jspdf` and `html2canvas` directly in the browser.
- **🤖 Context-Aware AI Biosafety Chatbot**:
  - Integrated OpenRouter API conversational assistant grounded in standard CDC/NIH biosafety guidelines to assist auditors with protocol lookup and hazard classification.
- **🌙 Theming & Accessibility**:
  - Persistent light and dark mode toggles styled with Tailwind CSS, animated with Framer Motion.

---

## 🧩 Component Hierarchy & Data Flow

```text
src/
├── main.jsx                     # Application Root & React DOM Mounting
└── App.jsx                      # App Shell, Routing & Context Providers
    ├── Navbar & Sidebar         # Navigation & Theme Toggle (Dark/Light)
    ├── LoginPage.jsx            # Auth Gateway with Auto-fill Demo
    ├── DashboardView            # KPI Cards, Trend Visualizations (Recharts)
    ├── InspectionModule         # Checklist Builder & Audit Scoring
    ├── EquipmentTracker         # Inventory Grid with Filtering & Search
    ├── IncidentReporter         # Incident Submission Form & Timeline
    ├── ReportGenerator          # PDF Preview & Export Canvas
    └── Chatbot.jsx              # Floating Draggable OpenRouter AI Assistant
```

---

## 🛠️ Tech Stack

| Domain | Technology | Description |
|:---|:---|:---|
| **Core Framework** | React.js 18.3 | Declarative component architecture and virtual DOM diffing |
| **Build Tool** | Vite 7.2 | Instant Hot Module Replacement (HMR) and optimized Rollup bundler |
| **Routing** | React Router DOM 7.9 | Client-side declarative application routing |
| **Styling** | Tailwind CSS 3.4 | Utility-first responsive design system |
| **Animations** | Framer Motion 12.2 | Physics-based UI transitions and modal animations |
| **Data Visualization** | Recharts 2.15 | Composable SVG charting library |
| **PDF Reporting** | jsPDF + html2canvas | Browser-side DOM-to-PDF rendering engine |
| **Icons** | Lucide React | High-performance SVG icon components |
| **AI Integration** | OpenRouter API / OpenAI SDK | LLM-assisted biosafety advice and recommendations |

---

## 📂 Project Structure

```text
Biosafety-Audit-Website/
├── public/                 # Static assets, logos, and favicons
├── src/
│   ├── assests/            # Vector graphics and illustration assets
│   ├── components/         # Reusable feature modules
│   │   ├── Chatbot.jsx     # AI Biosafety Assistant interface
│   │   └── LoginPage.jsx   # Authentication component
│   ├── lib/                # Utility helpers and formatters
│   ├── App.jsx             # Main router and master layout
│   ├── App.css             # Component-level layout styles
│   ├── index.css           # Tailwind base styles and theme tokens
│   └── main.jsx            # Entry point mounting root DOM
├── .env.example            # Environment variables template
├── .gitignore              # Version control ignore definitions
├── package.json            # NPM dependencies and scripts
├── tailwind.config.js      # Tailwind design system configuration
├── vite.config.js          # Vite build pipeline and plugin config
└── README.md               # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js**: `v18.0.0` or higher
- **npm** (or `pnpm` / `yarn`)

### Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/arnav-bansal-20/Biosafety-Audit-Website.git
   cd Biosafety-Audit-Website
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

### Environment Configuration

Copy the example environment file and customize your variables:
```bash
cp .env.example .env
```

Configure `.env`:
```env
# OpenRouter API Key for AI Chatbot Assistant (Optional)
# Get a key at https://openrouter.ai/keys
VITE_OPENROUTER_API_KEY=your_openrouter_api_key_here

# Administrator Credentials (Defaults provided for demo)
VITE_ADMIN_USER=admin
VITE_ADMIN_PASS=biosafety
```

> **Security Note**: Never commit `.env` into source control. All secrets are managed via Vite environment prefixes (`VITE_`).

### Available Scripts

| Command | Action |
|:---|:---|
| `npm run dev` | Starts Vite local development server at `http://localhost:5173` |
| `npm run build` | Compiles optimized production bundle in `dist/` |
| `npm run preview` | Locally serves production build for QA verification |
| `npm run lint` | Executes ESLint to verify code quality and style standards |

---

## 🔐 Demo Credentials

For rapid evaluation and testing, the application includes pre-configured demo access:

| Username | Password | Role | Access Scope |
|:---|:---|:---|:---|
| `admin` | `biosafety` | Lead Safety Auditor | Full System Administration & Audit Generation |

*(Click the **Auto-fill Demo Credentials** button on the login screen for instant access).*

---

## 🤖 AI Assistant & API Integration

The embedded AI Chatbot (`Chatbot.jsx`) connects to **OpenRouter's AI API** to provide contextual biosafety guidance:
- Answers inquiries regarding **Biosafety Levels (BSL-1 through BSL-4)**, autoclave validation cycles, and chemical spill protocols.
- Features resilient error handling with fallback mock responses when an API key is not configured.
- Zero server backend requirement: calls are dispatched securely from client context with configurable rate limits.

---

## 👨‍💻 Author

**Arnav Bansal**
- GitHub: [@arnav-bansal-20](https://github.com/arnav-bansal-20)

---

## 📄 License
This project is licensed under the [MIT License](LICENSE).
