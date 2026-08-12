# ACE Code Sniper & Auto Redeemer

A fast, smart, and lightweight Roblox Code Sniper & Auto Redeemer built for Roblox executor environments.

## 🚀 Loadstring (Quick Execution)

To run this script in your executor (Solara, Wave, Delta, Synapse, etc.), use the following loadstring line:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/ace-code-sniper/main/main.lua"))()
```

*(Replace `YOUR_GITHUB_USERNAME` with your actual GitHub username once you push this repository to GitHub).*

---

## ✨ Features

- **Smart Multi-Format Code Sniper**: Captures codes sent message-by-message, full line-by-line, space/dash-separated, or single long codes automatically.
- **Auto Redemption Engine**: Types codes into code input boxes and fires redemption button clicks & `FocusLost` signals dynamically across any game UI.
- **Invalid Code Auto-Repaste**: If a code fails or expires, the sniper automatically restores the code back into the box for quick editing.
- **Responsive Dark Theme UI**: Custom interface with UI scaling for Mobile & PC, live console logs, and draggable window controls.
- **JSON Configuration Persistence**: Automatically saves and loads your preferences (`codeSniper`, `autoSubmit`, `submitAfter`, `retypeInvalid`).

---

## 🛠️ GitHub Repository Setup Instructions

To host your script on GitHub so anyone can load it using `loadstring`:

1. Create a new public repository on GitHub named `ace-code-sniper`.
2. Open terminal in this folder and run:
   ```bash
   git init
   git add .
   git commit -m "Initial release of ACE Code Sniper"
   git branch -M main
   git remote add origin https://github.com/YOUR_GITHUB_USERNAME/ace-code-sniper.git
   git push -u origin main
   ```
3. Once pushed, copy your raw GitHub URL for `main.lua` and use it in your Roblox executor `loadstring`.
