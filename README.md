# Vayu • Personal Real-Time UV Exposure Guardian

Every day, millions of people step outside without realizing how quickly the sun can damage their skin. While skin cancer remains one of the most common cancers worldwide, most people still make health decisions based on a single, isolated number shown in a generic weather app—the UV Index. 

That number tells you how intense the sun is, but it completely fails to tell you how long *your* specific skin can safely handle that exposure. Someone with very fair skin can start burning in minutes, while someone with darker skin may tolerate the sun much longer. Because standard apps treat everyone exactly the same, people constantly underestimate their exposure, leading to painful sunburns, premature skin aging, eye damage, and an increased risk of skin cancer.

**That's why we built Vayu.**

Vayu is a Personal Real-Time UV Exposure Guardian powered by the Model Context Protocol (MCP). Instead of giving generic weather information, it equips AI assistants with specialized dermatological and environmental intelligence, allowing them to deliver personalized, real-time sun safety recommendations based on who you are, where you are, and how dangerous the current UV conditions actually are.

---

## ⚡ Key Features

*   **Intelligent MCP Orchestration:** Seamlessly integrates with AI models via the Model Context Protocol, allowing agents to fetch, analyze, and act on live UV data.
*   **Fitzpatrick Skin Profiling:** Dynamically calculates maximum safe exposure times based on clinical dermatological baselines (Skin Types I-VI).
*   **Clinical Impact & Precautions:** Translates raw UV data into actionable physiological impact warnings and necessary protective measures (e.g., SPF requirements, shade recommendations).
*   **Reverse Geocoding:** Automatically translates raw latitude and longitude coordinates into localized city/region names for contextual awareness.
*   **Minimalist UI/UX:** Features a crisp, official white-and-gray aesthetic designed to look like a clinical medical or meteorological report.

## 🛠️ Tech Stack

*   **Framework:** Next.js / React (Server & Client Components)
*   **Styling:** Tailwind CSS (JIT via CDN for dynamic class generation)
*   **Architecture:** Model Context Protocol (MCP) Dual Transport (HTTP + STDIO)
*   **Deployment:** NitroStack / NitroCloud (Serverless Edge Hosting)
*   **APIs:** BigDataCloud Reverse Geocoding (Free Tier)

---

## 🚀 Getting Started

### Local Development
To run Vayu locally and test the widget interface:

1. Clone the repository and install dependencies:
   ```bash
   npm install

Start the development server:

Bash
npm run dev
The server will initialize the MCP endpoints and the local Next.js environment on http://localhost:3000.

Production Build
To compile the highly optimized production build locally:

Bash
npm run build
npm start
☁️ Cloud Deployment (NitroStack)
Vayu is configured for seamless deployment on NitroCloud.

Important Deployment Note for Cloud Environments:
To ensure the cloud load balancer can successfully complete its health checks and avoid 504 Gateway Timeout errors, the host must be bound to 0.0.0.0.

This is handled via the .env.production file included in the repository:

Code snippet
HOST=0.0.0.0
PORT=3000
NITROSTACK_APP_MODE=universal
(Ensure any required AI provider API keys, such as OPENAI_API_KEY, are securely added directly to the NitroStack Dashboard's Environment Variables section, not committed to version control).

🛡️ Understanding the Scale
The Global Solar UV Index is a standardized measurement of the intensity of sunburn-producing ultraviolet radiation. The scale ranges from 0 (Minimal) to 11+ (Extreme). Vayu leverages this baseline, cross-referenced with your personal skin profile, to act as an active guardian against cellular damage.

   
