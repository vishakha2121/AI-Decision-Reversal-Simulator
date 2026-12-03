# 🧠 AI Decision Reversal Simulator

An interactive, full-stack web application that visualizes how AI-driven decisions change (or reverse) when input assumptions, constraints, and variables are modified. 

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

## 📌 Overview
AI systems make high-stakes decisions (loan approvals, hiring, etc.) based on specific inputs. However, users rarely see how sensitive these decisions are. A small change in income or credit score can completely reverse the outcome.

The **AI Decision Reversal Simulator** solves this by providing a platform where users can:
1. Input scenario variables (Income, Age, Credit Score, Existing Loans, Employment Type).
2. Run the **AI Decision Engine** to get a verdict (Approved/Rejected) with a confidence score and reasoning.
3. Compare two scenarios side-by-side to instantly detect if the decision **reversed**.
4. Visualize the Approve/Reject scores using dynamic charts.

## ✨ Key Features
- 🎛️ **Interactive Scenario Builder** – Tweak inputs and run simulations in real-time.
- 🔁 **Reversal Detection** – Automatically flags when a decision flips from Approved to Rejected (or vice versa).
- 🧾 **Explainable AI (XAI)** – Lists the exact rules that triggered the decision.
- 📊 **Visual Comparison** – Bar charts showing the weight of Approve vs. Reject signals.
- 🎨 **Modern UI/UX** – Glassmorphism design, smooth Framer Motion animations, fully responsive.
- 🕘 **History Storage** – Saves simulation history in MongoDB.

## 🛠️ Tech Stack
- **Frontend:** React.js, Vite, TailwindCSS, Framer Motion, Recharts, Axios, Lucide React.
- **Backend:** Node.js, Express.js.
- **Database:** MongoDB (Mongoose).
- **AI Logic:** Weighted Rule-Based Decision Engine.

---

## 🚀 Getting Started (Local Setup)

Follow these steps to run the project on your local machine.

### 1. Clone the repository
```bash
git clone https://github.com/vishakha2121/AI-Decision-Reversal-Simulator.git
cd AI-Decision-Reversal-Simulator