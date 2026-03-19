# 🚀 Local AI + HubSpot Development Workflow

This project demonstrates a **fully local AI-powered development workflow** using:

* 🧠 **Ollama (Local LLM)**
* 💻 **VS Code (AI coding with Continue)**
* ⚙️ **HubSpot CLI (Deployment)**

The goal is to build a **HubSpot Custom Module using local AI** and upload it via CLI — without relying on paid APIs.

---

# 🎯 Purpose

* Use **free, local AI models** for development
* Generate code directly inside VS Code
* Build a **HubSpot custom module**
* Deploy it using **HubSpot CLI**
* Demonstrate a real developer workflow

---

# 🧩 Full Workflow Overview

1. Install and run Ollama (local AI)
2. Download and test a model
3. Connect AI to VS Code
4. Generate HubSpot module code using AI
5. Upload project using HubSpot CLI
6. Verify module in HubSpot Design Manager

---

# 🛠️ 1. Install Ollama

Download from:
👉 https://ollama.com

Verify installation:

```bash
ollama --version
```

---

# 📦 2. Download Model

Recommended model:

```bash
ollama pull llama3.1:8b
```

Alternative models:

```bash
ollama pull mistral
ollama pull deepseek-coder
```

---

# 📋 3. Manage Models

### List installed models

```bash
ollama list
```

### Remove a model

```bash
ollama rm llama3.1:8b
```

### Update model

```bash
ollama pull llama3.1:8b
```

---

# ▶️ 4. Run AI Model

```bash
ollama run llama3.1:8b
```

Example prompt:

```
Create a HubSpot custom module with title, image, and button
```

---

# ⚙️ 5. Run Ollama Server (for VS Code)

```bash
ollama serve
```

Default API:

```
http://localhost:11434
```

---

# 💻 6. VS Code Setup (AI Integration)

Install extension:

* **Continue** (recommended)

Steps:

1. Open VS Code
2. Install Continue extension
3. Connect to Ollama:

   ```
   http://localhost:11434
   ```
4. Start generating code using AI

---

# 🧱 7. Create HubSpot Custom Module

Example structure:

```
my-project/
  └── modules/
        └── custom-card/
              ├── module.html
              ├── module.css
              ├── module.js
              └── fields.json
```

### Files description:

* **module.html** → UI structure
* **module.css** → styling
* **module.js** → interactions (optional)
* **fields.json** → HubSpot editable fields

---

# ⚙️ 8. HubSpot CLI Setup

Install CLI:

```bash
npm install -g @hubspot/cli
```

Authenticate:

```bash
hs auth
```

Create project:

```bash
hs project create
```

---

# 🚀 9. Upload to HubSpot

```bash
hs project upload
```

Or watch mode:

```bash
hs watch
```

---

# 🧪 10. Verify in HubSpot

* Go to **Design Manager**
* Find your module
* Add it to a page
* Confirm it works

---

# 📊 11. Check Storage (Optional)

```bash
du -sh ~/.ollama
```

---

# 💡 Recommended Model

* **llama3.1:8b** → Best balance (recommended)
* **mistral** → Faster, lightweight
* **deepseek-coder** → Best for coding tasks

---

# ⚡ Notes

* Requires ~5GB storage per model
* Works fully offline after download
* Optimized for Apple Silicon (M1/M2/M3)
* Close heavy apps for better performance

---

# 🎥 Demo

This project includes a demo of:

* AI generating code in VS Code
* Creating a HubSpot module
* Uploading via CLI
* Verifying in HubSpot

---

# ✅ Summary

* Local AI (Ollama) replaces paid APIs
* VS Code becomes AI-powered IDE
* HubSpot CLI handles deployment
* Full workflow is fast, free, and offline

---

🚀 This setup enables efficient and cost-free AI-assisted development for HubSpot projects.
