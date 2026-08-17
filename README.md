# 🤖 AI Sales Intelligence Agent

An AI-powered sales intelligence system that analyzes customer and salesperson conversations from audio recordings and transforms them into actionable business insights.

The system uses **Whisper for speech-to-text** and a **local open-source language model** for sales conversation analysis. It identifies customer intent, pain points, objections, buying signals, lead status, salesperson performance, and recommended next steps.

---

## 🚀 Project Overview

Sales teams often spend a significant amount of time reviewing customer conversations manually. Important information such as customer needs, objections, buying signals, and follow-up actions can easily be missed.

The **AI Sales Intelligence Agent** automates this process.

It takes salesperson and customer audio recordings as input, converts speech into text, analyzes the conversation using an AI language model, and generates a structured sales intelligence report.

### Input

🎙️ Customer & Salesperson Audio Recordings

### Output

📊 Sales Intelligence Analysis  
🎯 Lead Qualification  
👤 Salesperson Performance Score  
💡 Actionable Recommendations  
📄 Automated Sales Report

---

## ✨ Key Features

### 🎙️ Audio Processing
- Supports customer and salesperson audio recordings
- Processes `.m4a`, `.wav`, and `.mp3` files
- Organizes conversation recordings for analysis

### 📝 Speech-to-Text
- Uses **OpenAI Whisper**
- Converts audio conversations into text
- Supports natural conversational speech

### 🤖 AI Conversation Analysis
The local AI model analyzes the conversation and identifies:

- Customer Intent
- Pain Points
- Customer Objections
- Buying Signals
- Customer Sentiment
- Lead Status
- Salesperson Performance
- Strengths and Improvements
- Action Items
- Recommended Next Steps

### 📊 Sales Scorecard

The system generates:

- Lead Status: Cold / Warm / Hot
- Salesperson Performance Score
- Recommended Follow-up Action

### 📈 Sales Intelligence Dashboard

A visual dashboard provides an easy-to-understand overview of:

- Salesperson Performance
- Lead Strength
- Lead Status
- Recommended Actions

### 🎯 Actionable Recommendations

The system automatically generates business recommendations based on the conversation.

For example:

- Follow up with the customer
- Send requested product demo
- Provide pricing information
- Address customer objections
- Improve objection handling

### 📄 Automated Report Generation

The system generates a structured sales intelligence report that can be saved and shared.

---

## 🧠 AI Pipeline

```text
Customer & Salesperson Audio
            ↓
      Audio Processing
            ↓
   Whisper Speech-to-Text
            ↓
    Conversation Preparation
            ↓
     Local AI Analysis
            ↓
    Sales Intelligence
            ↓
       Sales Scorecard
            ↓
      Visual Dashboard
            ↓
 Actionable Recommendations
            ↓
    Automated Sales Report
