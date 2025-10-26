# 🚀 Gemini CLI + Firebase MCP Demo - Complete Setup

## 📋 Overview

This is your complete setup for demonstrating Gemini CLI with MCP (Model Context Protocol) integration with Firebase Firestore. Everything is ready for your screen recording demo!

---

## ✅ What's Already Done

1. **Virtual Environment**: Created and activated at `/home/admin1/MCP_ Firebase/venv`
2. **Dependencies Installed**: 
   - Firebase Admin SDK ✅
   - MCP package ✅
   - Gemini CLI ✅
3. **Firebase Connection**: Tested and working ✅
4. **MCP Configuration**: Created at `~/.config/mcp/config.json` ✅
5. **Service Account**: Ready at `/home/admin1/MCP_ Firebase/test-mcp-84832-firebase-adminsdk-fbsvc-a26c094e84.json` ✅

---

## 🔑 Missing: Gemini API Token

**You need to get a Gemini API token** from: https://aistudio.google.com/app/apikey

### Option 1: Create Config File
```bash
mkdir -p ~/.config
echo 'token = "YOUR_GEMINI_API_TOKEN_HERE"' > ~/.config/gemini-cli.toml
```

### Option 2: Use Token in Commands
Add `-t "YOUR_TOKEN"` to all gemini-cli commands

---

## 🎬 Ready-to-Record Commands

### 1. Environment Setup
```bash
cd "/home/admin1/MCP_ Firebase"
source venv/bin/activate
```

### 2. Verification
```bash
gemini-cli -t "YOUR_TOKEN" -h
python -c "import firebase_admin; print('Firebase ready')"
cat ~/.config/mcp/config.json
```

### 3. Demo Queries (5+ operations)

#### Query 1: List Documents
```bash
gemini-cli -t "YOUR_TOKEN" "List all documents from the 'users' collection in Firebase"
```

#### Query 2: Get Single Document
```bash
gemini-cli -t "YOUR_TOKEN" "Get the document with ID 'user123' from the 'users' collection"
```

#### Query 3: Insert Document
```bash
gemini-cli -t "YOUR_TOKEN" "Insert a new document into the 'users' collection with the following data: name='John Doe', email='john@example.com', age=30, city='New York'"
```

#### Query 4: Update Document
```bash
gemini-cli -t "YOUR_TOKEN" "Update the 'age' field to 31 for the document with ID 'user123' in the 'users' collection"
```

#### Query 5: Delete Document
```bash
gemini-cli -t "YOUR_TOKEN" "Delete the document with ID 'user123' from the 'users' collection"
```

#### Query 6: Complex Query (Bonus)
```bash
gemini-cli -t "YOUR_TOKEN" "Find all users in the 'users' collection where age is greater than 25 and city is 'New York'"
```

---

## 📁 Files Created

- `SETUP_GUIDE.md` - Step-by-step setup instructions
- `MCP_CONFIG.md` - MCP configuration details
- `DEMO_QUERIES.md` - All demo queries with explanations
- `DEMO_SCRIPT.md` - Complete recording script
- `GEMINI_CONFIG.md` - Gemini API token setup
- `~/.config/mcp/config.json` - MCP configuration file

---

## 🎯 Project Details

- **Project ID**: `test-mcp-84832`
- **Service Account**: `firebase-adminsdk-fbsvc@test-mcp-84832.iam.gserviceaccount.com`
- **Environment**: Ubuntu Linux, Python 3.12
- **Virtual Environment**: `/home/admin1/MCP_ Firebase/venv`

---

## 🚨 Important Notes

1. **Get your Gemini API token** before recording
2. **Test one query first** to ensure everything works
3. **Keep commands copy-paste friendly** for the demo
4. **Handle errors gracefully** if they occur
5. **Explain each step** during recording

---

## 🎬 Recording Tips

- Start with environment setup
- Show each command being typed
- Explain what each query does
- Highlight important results
- Keep pace steady and clear
- End with a summary of benefits

---

## ✅ You're Ready!

Everything is set up and ready for your demo recording. Just get your Gemini API token and you can start recording immediately!

**Next Step**: Get your Gemini API token from https://aistudio.google.com/app/apikey



