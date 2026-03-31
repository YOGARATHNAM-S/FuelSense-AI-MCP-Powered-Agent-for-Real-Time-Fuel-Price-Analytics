# FuelSense AI: MCP-Powered Agent for Real-Time Fuel Price Analytics

[![Google Cloud](https://img.shields.io/badge/Blog-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)](https://cloud.google.com/blog/products/ai-machine-learning/announcing-official-mcp-support-for-google-services)
[![Model Context Protocol](https://img.shields.io/badge/MCP-Enabled-blue?style=for-the-badge)](https://modelcontextprotocol.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Full%20Stack-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

## 📋 Project Overview

**FuelSense AI** is an intelligent agent system that demonstrates the convergence of AI-powered decision making with real-time data analytics. The project showcases how **Model Context Protocol (MCP)** servers can be leveraged with Gemini AI agents to provide actionable insights into fuel price trends across India.

### Core Value Proposition

> **"How can an AI agent help businesses and consumers make data-driven decisions about fuel purchases and logistics optimization?"**

By integrating with BigQuery datasets, demographic data, and real-world geospatial context, FuelSense AI provides:
- 📊 Real-time fuel price trend analysis
- 🗺️ Geospatial insights for location-based pricing strategies
- 📈 Predictive forecasting for fuel price movements
- 🎯 Actionable recommendations for fuel procurement

---

## 🏗️ Architecture

The project is organized into two main components:

### 1. **AllStrides Full-Stack Application** (`/allstrides`)
A unified TypeScript application serving as the platform's user interface and backend infrastructure.

**Stack:**
- **Frontend:** React (TypeScript) with responsive UI components
- **Backend:** Node.js / Express (TypeScript) with REST API
- **Database:** SQLite with Sequelize ORM
- **Real-time Communication:** WebSocket support
- **Deployment:** Containerized with Docker

**Key Features:**
- User authentication and profile management
- Event management and CRUD operations
- Real-time chat interface
- RSVP and user engagement tracking

**Structure:**
```
allstrides/
├── frontend/          # React SPA with chat, events, auth pages
├── server/            # Express API with auth, events, chat, user routes
├── docker-compose.yml # Multi-container orchestration
└── Dockerfile         # Production container image
```

### 2. **AI Agent & MCP Server** (`/model`)
An AI-powered agent that orchestrates data from Google Cloud services and provides intelligent insights.

**Stack:**
- **Agent Framework:** ADK (Agent Development Kit)
- **LLM:** Gemini 3 Pro Preview
- **Data Platform:** Google BigQuery
- **Geospatial Services:** Google Maps API
- **Language:** Python with MCP integration

**Datasets:**
- `fuel_prices_india.csv` - Historical fuel pricing data
- `foot_traffic.csv` - Location-based activity metrics
- `demographics.csv` - Population and market segmentation
- `fuel_tax.csv` - Regional tax information
- `fuel_trends.csv` - Aggregated trend analysis

**Agent Capabilities:**
- Query BigQuery for macro fuel trends
- Analyze market data and competitor insights
- Validate geospatial considerations with Google Maps
- Generate revenue forecasts and pricing strategies
- Provide data-backed recommendations

---

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ (for AllStrides)
- Python 3.9+ (for AI Agent)
- Docker & Docker Compose
- Google Cloud credentials (BigQuery, Maps API)
- Environment variables configured

### Installation

#### AllStrides Application
```bash
cd allstrides

# Install dependencies
npm install

# Frontend setup
cd frontend && npm install && cd ..

# Server setup
cd server && npm install && cd ..

# Start with Docker Compose
docker-compose up --build
```

#### AI Agent Setup
```bash
cd model

# Install dependencies
pip install -r requirements.txt

# Setup environment
bash setup/setup_env.sh

# Setup BigQuery (requires Google Cloud credentials)
bash setup/setup_bigquery.sh

# Run agent
python adk_agent/agent.py
```

---

## 📁 Project Structure

```
FuelsenseAI/
├── allstrides/                    # Full-stack TypeScript application
│   ├── frontend/                  # React SPA
│   │   ├── src/
│   │   │   ├── components/        # Reusable UI components
│   │   │   ├── pages/             # Route pages (auth, events, chat)
│   │   │   └── App.tsx            # Main app component
│   │   └── public/                # Static assets
│   ├── server/                    # Express backend
│   │   ├── src/
│   │   │   ├── routes/            # API endpoints
│   │   │   ├── models/            # Database models
│   │   │   ├── middleware/        # Auth & utilities
│   │   │   └── index.ts           # Server entry point
│   │   └── package.json
│   ├── docker-compose.yml         # Container orchestration
│   ├── Dockerfile                 # Production image
│   └── README.md                  # AllStrides documentation
│
├── model/                         # AI Agent & MCP Server
│   ├── adk_agent/
│   │   ├── mcp_bakery_app/        # MCP implementation
│   │   │   ├── agent.py           # Agent orchestration logic
│   │   │   └── tools.py           # MCP tools and integrations
│   │   └── agent.py               # Main agent entry
│   ├── setup/
│   │   ├── setup_env.sh           # Environment configuration
│   │   └── setup_bigquery.sh      # BigQuery initialization
│   ├── data/                      # CSV datasets
│   │   ├── fuel_prices_india.csv
│   │   ├── foot_traffic.csv
│   │   ├── demographics.csv
│   │   ├── fuel_tax.csv
│   │   └── fuel_trends.csv
│   ├── cleanup/                   # Cleanup utilities
│   ├── requirements.txt           # Python dependencies
│   └── README.md                  # Agent documentation
│
└── README.md                      # This file
```

---

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory with:

```bash
# Google Cloud
GOOGLE_CLOUD_PROJECT_ID=your-project-id
BIGQUERY_DATASET_ID=fuel_analytics
GOOGLE_MAPS_API_KEY=your-api-key

# Database
DATABASE_URL=sqlite:./allstrides.db

# Server
PORT=3001
NODE_ENV=development

# Agent
GEMINI_API_KEY=your-gemini-key
```

---

## 🤖 MCP Integration

FuelSense AI integrates with MCP servers to provide:

1. **Developer Knowledge MCP** - Analyzes application structure and architecture
2. **BigQuery MCP** - Queries fuel price data, demographics, and trends
3. **Google Maps MCP** - Provides geospatial validation and location insights

These integrations allow the AI agent to autonomously:
- Fetch real-time fuel price data
- Identify market trends and patterns
- Validate location-based insights
- Generate actionable recommendations

---

## 📊 Data Flow

```
User Request
    ↓
Gemini AI Agent (with MCP access)
    ↓
┌─────────────────────────────────┐
│   MCP Servers                   │
├─────────────────────────────────┤
│ • BigQuery (fuel prices, data)  │
│ • Google Maps (geospatial)      │
│ • Developer Knowledge (insights)│
└─────────────────────────────────┘
    ↓
Data Analysis & Recommendations
    ↓
AllStrides Frontend (User Dashboard)
```

---

## 🧪 Testing & Development

### Running the Application Locally

```bash
# Terminal 1: Start backend
cd allstrides/server
npm run dev

# Terminal 2: Start frontend
cd allstrides/frontend
npm start

# Terminal 3: Run AI Agent
cd model
python adk_agent/agent.py
```

### Running Tests

```bash
# Backend tests
cd allstrides/server
npm test

# Frontend tests
cd allstrides/frontend
npm test

# Python agent tests (if available)
cd model
pytest
```

---

## 📚 Documentation

- [AllStrides Application Guide](./allstrides/README.md) - Full-stack application details
- [AI Agent Documentation](./model/README.md) - MCP agent implementation
- [Migration Lab](./allstrides/full_stack_app_migration_lab.md) - Cloud migration walkthrough

---

## 🐳 Docker Deployment

### Build and Run with Docker Compose

```bash
cd allstrides
docker-compose up --build
```

The application will be available at `http://localhost:3000`

### Production Deployment

```bash
docker build -t fuelsense-ai:latest .
docker run -p 3000:3000 -p 3001:3001 fuelsense-ai:latest
```

---

## 🔒 Security Considerations

- Always use environment variables for sensitive credentials
- Validate and sanitize all user inputs
- Use HTTPS in production environments
- Implement proper authentication and authorization
- Keep dependencies up to date
- Follow Google Cloud security best practices

---

## 🤝 Contributing

1. Create a feature branch (`git checkout -b feature/YourFeature`)
2. Commit your changes (`git commit -m 'Add some feature'`)
3. Push to the branch (`git push origin feature/YourFeature`)
4. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file in the allstrides directory for details.

---

## 📞 Support & Resources

- **Google Cloud MCP Blog:** [Official Announcement](https://cloud.google.com/blog/products/ai-machine-learning/announcing-official-mcp-support-for-google-services)
- **Model Context Protocol:** [modelcontextprotocol.io](https://modelcontextprotocol.io/)
- **Google Cloud Documentation:** [cloud.google.com/docs](https://cloud.google.com/docs)


---
## Output
![My Project Screenshot](output/o1.png)

![My Project Screenshot](output/o2.png)

![My Project Screenshot](output/o3.png)
---
---
## Live link:[FuelSenseAI](https://bakery-274952478977.europe-west1.run.app)
---
---

## 🎯 Next Steps

- [ ] Set up Google Cloud project and credentials
- [ ] Configure BigQuery datasets
- [ ] Deploy AllStrides to Cloud Run
- [ ] Integrate additional data sources
- [ ] Implement advanced analytics features
- [ ] Set up monitoring and alerting

---

**Built with ❤️ using Google Cloud, MCP, and TypeScript**
