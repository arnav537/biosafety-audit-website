# 🧪 Biosafety Audit Website

A modern **Biosafety Audit Website** developed to streamline the inspection, monitoring, and management of laboratory biosafety practices. The application provides an intuitive dashboard for managing laboratories, equipment, inspections, incidents, and audit reports, helping organizations maintain compliance with biosafety standards and improve laboratory safety.

Built with **React**, **Vite**, and modern front-end technologies, the project features a responsive interface, interactive dashboards, and data visualization components to provide meaningful insights into laboratory performance. It serves as an excellent academic and practical project for learning web development, dashboard design, and biosafety management systems.

---

## 📖 Features

- 📊 Interactive Dashboard with Safety Metrics
- 🧪 Laboratory Management
- 🔬 Equipment Tracking and Monitoring
- ✅ Inspection Management
- ⚠️ Incident Reporting
- 📄 Audit Report Generation
- 📈 Charts and Data Visualization
- 🔍 Search and Filter Records
- 🌙 Light & Dark Mode
- 🤖 Integrated AI Chatbot Support (OpenRouter API)
- 🔐 User Login Authentication with Demo Credentials
- 📱 Fully Responsive Design

---

## 🛠️ Technologies Used

- React.js 18
- Vite
- JavaScript (ES6+)
- HTML5 & CSS3
- Tailwind CSS
- React Router
- Recharts
- Framer Motion
- Lucide React Icons
- UUID

---

## 📂 Project Structure

```text
Biosafety-Audit-Website/
│
├── public/                 # Static assets
├── src/
│   ├── assests/            # Project SVGs & images
│   ├── components/         # Reusable React UI & feature components
│   │   ├── Chatbot.jsx     # AI Assistant Chatbot
│   │   └── LoginPage.jsx   # Authentication screen
│   ├── lib/                # Utility helpers
│   ├── App.jsx             # Main dashboard & audit routing
│   ├── App.css             # Component-level styles
│   ├── index.css           # Tailwind & base styling
│   └── main.jsx            # Application entry point
├── .env.example            # Environment variables template
├── .gitignore              # Ignored files, build outputs & secrets
├── package.json            # Dependencies and npm scripts
├── vite.config.js          # Vite build configuration
└── README.md               # Project documentation
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/arnav-bansal-20/Biosafety-Audit-Website.git
cd Biosafety-Audit-Website
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Configuration

Create a local `.env` file from the provided template:

```bash
cp .env.example .env
```

Optionally configure the following environment variables in `.env`:

```env
# OpenRouter API Key for AI Chatbot Assistant (Optional)
# Get a free key at https://openrouter.ai/keys
VITE_OPENROUTER_API_KEY=your_openrouter_api_key_here

# Custom Login Credentials (Defaults to admin / biosafety)
VITE_ADMIN_USER=admin
VITE_ADMIN_PASS=biosafety
```

> **Note:** `.env` is listed in `.gitignore` to prevent any sensitive API keys or personal credentials from being committed to version control.

### 4. Start the Development Server

```bash
npm run dev
```

The application will typically be accessible at `http://localhost:5173`.

### 5. Build for Production

```bash
npm run build
```

---

## 🔐 Demo Credentials

For quick evaluation and testing:

| Username | Password | Role |
| :--- | :--- | :--- |
| `admin` | `biosafety` | System Administrator / Auditor |

*(You can also use the one-click "Auto-fill" button directly on the login page).*

---

## 🎯 Learning Objectives

This project demonstrates:

- Modern React Development & Component Architecture
- Client-Side Routing and Dynamic State Management
- Interactive Dashboard Design with Recharts
- AI Assistant Integration via OpenRouter API
- Secure Environment Handling via Vite `.env`
- Responsive UI Design with Tailwind CSS & Framer Motion
- Laboratory Biosafety & Compliance Management Workflows

---

## ✨ Highlights

- Modern and responsive user interface with glassmorphic styling
- Interactive analytics dashboard with compliance gauges and metrics
- Dark and light theme toggle support
- Smooth animations with Framer Motion
- Clean separation of concerns and production-ready build configuration

---

## 📌 Future Enhancements

- Role-Based Access Control (Auditor, Lab Manager, Admin)
- Backend Cloud Database Integration (PostgreSQL / Firebase)
- Real-Time Push Notifications & Incident Alerts
- Automated PDF Audit Report Export
- Barcode/QR Code Equipment Tracking
- Mobile Application Version

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository, improve existing features, fix bugs, or add new functionality by submitting a pull request.

---

## 📄 License

This project is developed for educational and demonstration purposes. You are free to use, modify, and extend it for learning and research.

---

## 👨‍💻 Author

**Arnav Bansal**

B.Tech Computer Science Student | Full-Stack Web Development | Artificial Intelligence | Software Development
- GitHub: [@arnav-bansal-20](https://github.com/arnav-bansal-20)

---

## ⭐ Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub. Your support motivates future improvements and open-source contributions.

Happy Coding! 🚀
