# 🏨 Hotel Management System (Python)

## 📌 Overview
This is a simple **console-based Hotel Management System** written in Python.  
It allows users to manage room bookings, customer check-ins, and check-outs, along with basic billing functionality.

---

## ⚙️ Features

- 📋 View all rooms and their availability  
- 🛏️ Book rooms for customers  
- 🧾 Check-in with number of days  
- 💰 Generate bill during check-out  
- 🔄 Automatically updates room status  

---

## 🧱 Project Structure

The system is built using a single class:

### `Hotel`
Manages:
- Room details
- Customer records
- Booking and billing operations

---

## 🔧 Functionalities

### 1. Show Rooms
Displays:
- Room number
- Type (Single / Double / Suite)
- Price per day
- Status (Available / Booked)

### 2. Book Room
- Input: Customer name, Room number
- Prevents double booking

### 3. Check-In
- Input: Room number, Number of days
- Updates stay duration

### 4. Check-Out
- Calculates total bill:

