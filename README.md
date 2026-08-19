# SafeMed AI - Fake Drug Checker (3MTT Project AI-06)

## 📌 Project Overview
SafeMed AI is a full-stack web application designed to combat counterfeit and expired medicines. It provides instant drug authentication by querying a robust database of over 50,000 pharmaceutical records sourced from **Kaggle**. Users can search by drug name, batch number, NAFDAC number, barcode, or use the built-in live camera barcode scanner.

## 🚀 Live Demo
Access the live application here: [https://fake-drug-checker.vercel.app](https://fake-drug-checker.vercel.app)

## 🛠️ Features
- **Multi-Field Verification:** Search via Name, Batch Number, NAFDAC Number, or Barcode.
- **Expiry Risk Checking:** Automatically flags expired products relative to the current date.
- **Professional Status Distinction:** Differentiates between *Confirmed Genuine*, *Expired Risk*, *Counterfeit*, and *Not Verified in Database*.
- **Live Barcode Scanner:** Utilizes device cameras to instantly read and check product barcodes.
- **Cloud Database:** Powered by Supabase (PostgreSQL) handling 50,000+ medicine records securely.

## 💻 Tech Stack & Data Source
- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Database & Backend:** Supabase (PostgreSQL)
- **Dataset Source:** Pharmaceutical records curated from Kaggle
- **Libraries:** Supabase-js v2, Quagga2 (Barcode Scanner)
- **Deployment:** Vercel & GitHub

## 👨‍💻 Author
- **Name:** Muhammad Sani Adamu
- **Track:** AI & Machine Learning NextGen Cohort (3MTT)
- **Project Code:** AI-06
