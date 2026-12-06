# Snake Bite Terminal

An interactive, browser-based cybersecurity laboratory and terminal simulator designed for authorized red-team training, methodology practice, and defensive validation. Snake Bite pairs a dual-mode command-line interface (`bash` and `msfconsole` simulation) with AI-generated tool output, live network topology mapping, tactical advisory guidance, and a custom tool registry.

> **Disclaimer:** Snake Bite is a **simulation and educational workbench** for controlled laboratory environments and authorized security testing. It simulates terminal output using an AI backend rather than executing live network attacks from the browser. Always operate within authorized scopes and applicable laws.

---

## Features

- **Dual-Mode Interactive Terminal (`snakebite >` / `msf6 >`)**
  - Supports syntax highlighting for IPv4 addresses, TCP/UDP ports, CVE identifiers, and status indicators.
  - Enter `msfconsole` to switch into an interactive Metasploit-style prompt (`use`, `set`, `exploit`, `back`, `exit`).
- **Simulated Security Toolkit**
  - **Reconnaissance:** `nmap`, `gobuster`, `nslookup`, `bettercap`
  - **Vulnerability Scanning:** `nuclei`, `nikto`, `searchsploit`
  - **Exploitation Simulation:** `msfconsole`, `sqlmap`, `commix`
  - **Post-Exploitation:** `linpeas`, `winpeas`, `mimikatz`, `lsassy`, `responder`, `hydra`, `john`, `hashcat`
  - **Packet Capture:** `tcpdump`, `tshark`, `sniff_remote`
- **Live Network Topology (`NetworkMap`)**
  - Automatically parses IP addresses, hostnames, and open ports/services from `nmap`, `bettercap`, and `nslookup` output into a visual host graph.
- **Tactical Advisor & Vulnerability Intel**
  - Generates methodology-focused next steps (OWASP / PTES / Cyber Kill Chain) based on recent terminal history.
  - Analyzes discovered network nodes to surface potential vulnerabilities, CVEs, severity levels, and one-click simulated verification commands.
- **Custom Tool Registry**
  - Register custom command aliases with `{target}` template placeholders (persisted in `localStorage`) and stage them directly into the CLI.
- **Session Audit Log & After-Action Report (AAR)**
  - Tracks executed commands and system events in a live audit feed and exports findings, discovered hosts, and logs as a timestamped `.json` After-Action Report.
- **Portable & Desktop Packaging**
  - Includes a guide in [`PORTABLE_BUILD.md`](./PORTABLE_BUILD.md) for packaging with Electron (`.AppImage` / `.exe`) or deploying onto a Kali Live persistence USB.

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 6, Tailwind CSS v4
- **UI & Animation:** `lucide-react`, `motion`
- **AI Simulation:** `@google/genai` (configurable for local Ollama integration)

---

## Project Structure

```text
.
├── src/
│   ├── components/
│   │   ├── NetworkMap.tsx     # Discovered host & service topology view
│   │   └── Terminal.tsx       # Main workbench, CLI, registry, capture, and intel panels
│   ├── lib/
│   │   ├── gemini.ts          # AI simulation, entity extraction, advisor & exploit helpers
│   │   └── utils.ts           # Tailwind class merge utility
│   ├── App.tsx                # Root application shell
│   ├── index.css              # Tailwind v4 setup and custom scrollbar styles
│   └── main.tsx               # React DOM entry point
├── .env.example               # Environment variable template
├── PORTABLE_BUILD.md          # Electron & Kali Live USB deployment guide
├── index.html                 # HTML entry point
├── metadata.json              # App metadata
├── package.json               # Dependencies and scripts
├── tsconfig.json              # TypeScript configuration
└── vite.config.ts             # Vite build configuration
```

---

## Getting Started (Local Installation)

### Prerequisites

- **Node.js** v20+ and **npm**
- A **Gemini API key** (for cloud AI simulation) **or** a local **Ollama** instance (for offline simulation)

### 1. Clone and Install Dependencies

```bash
git clone https://github.com/<your-username>/snake-bite-terminal.git
cd snake-bite-terminal
npm install
```

### 2. Configure Environment Variables

Create a `.env.local` file in the project root (see `.env.example`):

```env
GEMINI_API_KEY="your_gemini_api_key_here"
```

### 3. Run the Development Server

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

### 4. Production Build & Type Check

```bash
npm run lint     # Run TypeScript type checking (tsc --noEmit)
npm run build    # Build production assets into dist/
npm run preview  # Preview the production build locally
```

---

## Running Offline with Local Ollama

To simulate terminal output completely offline using a local Ollama model:

1. Create a `Modelfile`:
   ```dockerfile
   FROM llama3.2
   PARAMETER temperature 0.7
   SYSTEM """
   You are a realistic Kali Linux terminal simulator for the Snake Bite Red Team environment. Output only realistic tool terminal output (headers, banners, progress, findings) with no preamble or explanation.
   """
   ```
2. Build and run the model with CORS enabled for local browser access:
   ```bash
   ollama pull llama3.2
   ollama create snakebite-sim -f Modelfile
   OLLAMA_ORIGINS="*" ollama serve
   ```
3. Point the simulation calls in `src/lib/gemini.ts` to `http://localhost:11434/api/generate` with `"model": "snakebite-sim"`.

---

## Portable & Bootable Deployment

See [`PORTABLE_BUILD.md`](./PORTABLE_BUILD.md) for instructions on wrapping the built `dist/` bundle in Electron (`.exe` / `.AppImage`) or adding it to a Kali Linux Live USB with persistence.

---

## Available CLI Commands

| Category | Commands |
| :--- | :--- |
| **System** | `help`, `whoami`, `clear`, `target <ip>` |
| **Reconnaissance** | `nmap`, `gobuster`, `nslookup`, `bettercap` |
| **Vulnerability** | `nuclei`, `nikto`, `searchsploit` |
| **Exploitation** | `msfconsole`, `sqlmap`, `commix` |
| **Post-Exploitation** | `linpeas`, `winpeas`, `mimikatz`, `lsassy`, `responder`, `hydra`, `john`, `hashcat` |
| **Packet Capture** | `tcpdump`, `tshark`, `sniff_remote` |

---

## License

Apache-2.0 — see source headers for details.
