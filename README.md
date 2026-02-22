# Ecommerce Performance Testing using Apache JMeter

## Overview
This project contains a performance testing suite for an Ecommerce web application using **Apache JMeter**. The test plan simulates real-world user behavior including login, browsing products, adding items to cart, and placing orders.

---
## 📌 Project Overview

The purpose of this project is to:

- Simulate multiple virtual users
- Perform load testing on Ecommerce workflows
- Measure system performance
- Identify bottlenecks
- Generate performance reports

---

## Tools Used
- **Apache JMeter**: An open-source software designed to load test functional behavior and measure performance.
- **Java**: Required to run JMeter.

## Getting Started

### Prerequisites
To get started with performance testing using JMeter, ensure you have the following tools installed:
- [Java Development Kit (JDK)](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)
- [Apache JMeter](https://jmeter.apache.org/)

---

## ⚙️ Test Components

### 🔹 Thread Group – `Ecommerce_Test`
- Number of Users (Threads)
- Ramp-Up Period
- Loop Count

### 🔹 HTTP Request Defaults
- Base URL configuration
- Protocol setup (HTTP/HTTPS)
- Port number configuration

### 🔹 CSV Data Set Config
- Reads login credentials from CSV file
- Supports data-driven testing
- Allows multiple users with different data

### 🔹 HTTP Header Manager
- Adds required headers like:
  - Content-Type
  - Authorization
  - Accept

### 🔹 Uniform Random Timer
- Simulates real user think time
- Adds random delay between requests

---

## 🔄 Test Scenarios

### 1️⃣ Login
- Send login request
- Validate successful authentication

### 2️⃣ Browse Products
- Load product listing page
- Validate response status

### 3️⃣ Add to Cart
- Add selected product to cart
- Validate cart update

### 4️⃣ Place Order
- Submit checkout request
- Validate successful order placement

---

## 📊 Reports & Monitoring

### 🔍 View Results Tree
- Used for debugging
- Shows request and response details

### 📈 Summary Report
Provides:
- Average Response Time
- Minimum & Maximum Response Time
- Throughput
- Error Percentage
- Transactions per Second

---

## 🛠️ Tools & Technologies

- Apache JMeter
- CSV Data Set Config
- HTTP Request Sampler
- Listeners (View Results Tree, Summary Report)

---

## 🚀 How to Execute

1. Install Apache JMeter
2. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ecommerce-jmeter-test.git


## OUTPUT
<img width="1899" height="914" alt="Screenshot 2026-02-22 115416" src="https://github.com/user-attachments/assets/6f7ae686-1b5b-4d6e-ab15-cc5db09d8b00" />


## Contributing
If you want to contribute to this project:
1. Fork the repository.
2. Create a new branch for your feature (git checkout -b feature-name).
3. Commit your changes (git commit -m 'Add some feature').
4. Push to the branch (git push origin feature-name).
5. Open a pull request.
## License
This project is licensed under the MIT License - see the LICENSE file for details.



