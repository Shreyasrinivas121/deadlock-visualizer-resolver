 # Deadlock Visualizer & Smart Resolver 🚀

## 🔥 Overview

A cloud-based system that detects and resolves deadlocks using graph visualization and serverless architecture.

---

## ☁️ AWS Architecture

* AWS Lambda → Deadlock detection logic
* API Gateway → API endpoint
* Amazon S3 → Frontend hosting

---

## ⚙️ Features

* Deadlock detection using graph cycles
* Interactive visualization (D3.js)
* Smart deadlock resolution
* Metrics dashboard
* Graph animation

---

## 🧠 How it Works

1. User inputs resource allocation graph
2. Graph is sent to AWS Lambda via API Gateway
3. Cycle detection algorithm runs
4. Result is returned and visualized
5. Smart resolver removes process to break cycle

---

## 🚀 Live Demo

 http://deadlock-ui.s3-website.eu-north-1.amazonaws.com/

---

## 🛠 Tech Stack

* HTML, CSS, JavaScript
* D3.js
* AWS (Lambda, API Gateway, S3)

