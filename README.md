# 🦸‍♂️ Community Hero (Civic Intelligence Network)

An AI-native full-stack mobile application that gamifies local civic action. It allows citizens to map real-world neighborhood infrastructure issues (like potholes and hazards), earn verified Civic XP, and redeem neighborhood store vouchers.

## 🚀 Live Demo
(https://community-hero-1009701768073.us-west1.run.app)

## ✨ Key Features
* **Interactive Live Mapping:** Displays localized civic event pins utilizing mobile browser-level HTML5 geolocation coordinates.
* **Google Authenticated Profiles:** Seamless user onboarding and profile persistence via Firebase Google Sign-In.
* **Anti-Cheat Verification Protocol:** Newly reported hazards start at a locked, 0-XP `Pending` state. The item requires 3 distinct local neighbors to view the map and tap "Verify" to automatically shift the status to `Approved`, releasing the reward points securely and eliminating fake couch reporting.
* **Conditional Reward Marketplace:** A secured interface that monitors real-time database scores, automatically graying out and displaying "Need More XP" on items exceeding the user's current account balance.
* **"Local Legends" Leaderboard:** Ranks top neighborhood contributors dynamically to stimulate regional camaraderie and gamified competition.

## 🛠️ Tech Stack & Google Technologies Utilized
* **Google AI Studio (Build Mode):** Core engine used to rapidly generate and orchestrate the full-stack architecture through conversational natural language.
* **Firebase Authentication:** Handles secure citizen registration via Google Sign-In.
* **Cloud Firestore:** Real-time database framework handling user accounts, tracking verification arrays, and syncing live map data points.
* **Google Cloud Run:** Securely containerizes and hosts the live production web application.
* **Frontend Framework:** React / Vite.js with embedded CSS layouts.
* **Mapping Engine:** OpenStreetMap / Leaflet integration.

## 📦 How to Run Locally

1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/community-hero.git](https://github.com/YOUR_USERNAME/community-hero.git)
