# **WELCOME TO THE JEOPARDY GAME!**

## **Table of Contents**
1. [Team](#team)
2. [Project Scope](#project-scope)
   - [Game Features](#game-features)
   - [Post-Game Output](#post-game-output)
   - [Technical Implementation](#technical-implementation)

## **Team**
Our team is composed of:

| Name | Student ID |
|------|------------|
| Adara Ali-khan | 816039129 |
| Terrence Murray | 816038951 |
| Jaden Sooklal | 816039343 |

All members are students of Computing and Information Technology (DCIT) at the University of the West Indies, St. Augustine.

---

## **Project Scope**

This project aims to design and implement a **Multi-Player Jeopardy Game in Java**. The application supports 1 to 4 players competing in a turn-based quiz on a single device. The system dynamically loads game questions from multiple file formats, including **CSV, JSON, and XML**.

### **Game Features**
- Players take turns selecting categories and question values
- Points are awarded or deducted based on answer correctness
- Answered questions cannot be reused
- The game concludes when all questions are answered or the user exits

### **Post-Game Output**
After the game, the system automatically generates:
- **Summary Report**: Displays final scores and a detailed turn-by-turn record of gameplay
- **Process Mining Event Log**: CSV format capturing all interactions for analysis

### **Technical Implementation**
This project applies **Object-Oriented Design Principles**, adhering to **SOLID principles**, and incorporates **three design patterns** to ensure maintainability, extensibility, and testability. 

**Built with:**
- Maven (build management)
- JUnit (testing)
- GitHub (version control)