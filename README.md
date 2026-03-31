# 📱 Mobile App Reverse Engineering (Android APK)

## 📌 Overview
This project demonstrates reverse engineering and modification of an Android application (Retro Music Player v6.0.4) to analyze internal logic and alter application behavior.

---

## 🎯 Objectives
- Unlock premium features by bypassing license validation  
- Inject a custom banner message into the application  
- Understand APK structure and Android internals  

---

## 🛠️ Tools & Environment
- Kali Linux (Virtual Machine)  
- APKTool  
- JADX-GUI  
- Java SDK  
- Apksigner  

---

## 🔍 Key Activities

### 🔹 APK Analysis
- Decompiled APK using JADX to understand Java-level logic  
- Identified premium feature control logic  

### 🔹 Smali Code Modification
- Located method responsible for premium access  
- Modified logic to always return `true` (bypass license check)  

### 🔹 Feature Injection
- Added custom Toast message to verify successful modification  

### 🔹 Rebuilding & Signing
- Rebuilt APK using APKTool  
- Generated debug keystore  
- Signed APK using apksigner  

### 🔹 Testing
- Installed modified APK on device  
- Verified premium unlock and app stability  

---

## 📄 Project Report
👉 [View Full Report](./retro-music-reverse-engineering-report.pdf)

---

## 🧠 Skills Demonstrated
- Android Reverse Engineering  
- Smali Code Analysis  
- APK Modification & Repackaging  
- Mobile Security Testing  
- Debugging & Problem Solving  

---

## ⚠️ Ethical Note
This project was conducted strictly for educational purposes in a controlled environment. No unauthorized distribution or misuse of modified applications was performed.

---

## 🎯 Outcome
Successfully modified an Android application to unlock premium features and inject custom behavior, demonstrating strong skills in mobile security and reverse engineering.
