# ACE Code Sniper & Auto Redeemer

A fast, smart, and lightweight Roblox Code Sniper & Auto Redeemer built for Roblox executor environments.

## 🚀 Loadstring (Executable Script)

Copy and execute the code below in your executor (Solara, Wave, Delta, Synapse, MacSploit, etc.):

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/hamzagazlaoui33-tech/ace-code-sniper/master/main.lua"))()
```

---

## ✨ Features

- **Smart Multi-Format Code Sniper**: Captures codes sent message-by-message, full line-by-line, space/dash-separated, or single long codes automatically.
- **Auto Redemption Engine**: Types codes into code input boxes and fires redemption button clicks & `FocusLost` signals dynamically across any game UI.
- **Invalid Code Auto-Repaste**: If a code fails or expires, the sniper automatically restores the code back into the box for quick editing.
- **Responsive Dark Theme UI**: Custom interface with UI scaling for Mobile & PC, live console logs, and draggable window controls.
- **JSON Configuration Persistence**: Automatically saves and loads your preferences (`codeSniper`, `autoSubmit`, `submitAfter`, `retypeInvalid`).
