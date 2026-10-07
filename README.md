# 📱 Chiprel - Mobile Repair App & Web Portal

Chiprel is a modern mobile repair service application built with Flutter, backed by Appwrite, and features a beautifully designed, responsive web landing page for APK distribution. 

---

## 🎨 Theme & Branding
* **Primary Color:** Emerald Green (`#059669`)
* **Accent Color:** Brand Yellow (`#FFCE14`)
* **Backgrounds:** Light Grayish-Blue (`#F4FBF8`)

---

## 🚀 Features
1. **Easy Repair Booking:** Submit device details and get quick quotations.
2. **Live Tracking:** Track device status from "Pending" to "Out for Delivery".
3. **Digital E-Receipts:** Beautifully formatted digital invoices.
4. **Over-The-Air (OTA) Updates:** Force and Soft update management using Appwrite Database.

---

## 🛠️ Project Structure
```text
Chiprel_Project/
 ├── android/
 │    ├── app/
 │    │    ├── build.gradle.kts       <-- (Kotlin DSL configuration)
 │    │    └── upload-keystore.jks    <-- (Generated Keystore for App Signing)
 │    └── key.properties              <-- (Keystore credentials)
 ├── lib/                             <-- (Flutter App Code)
 ├── public/                          <-- (Web Landing Page Folder)
 │    ├── index.html                  <-- (Main website code with phone mockup)
 │    ├── logo.png                    <-- (Brand Logo)
 │    └── chiprel.apk                 <-- (Latest Signed Release APK)
 └── README.md
