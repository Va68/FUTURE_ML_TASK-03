# 🤖 Customer Support Chatbot

A Python-based **customer support chatbot** that can:  
- Respond to **greetings** (`Hi`, `Hello`, `Hey`) and farewells (`Bye`, `Goodbye`).  
- Classify customer queries into **Technical, Billing, Account, or General issues**.  
- Provide **appropriate responses** based on the predicted intent.  

Built using **Logistic Regression** and **TF-IDF vectorization** for text classification.

---

## 📂 Dataset
- `customer_support_tickets.csv`  
- Columns:
  - `Ticket Description`: Customer's query  
  - `Ticket Type`: Intent/Category  

Example:

| Ticket Description            | Ticket Type       |
|-------------------------------|-----------------|
| My internet is not working    | Technical issue |
| I was overcharged this month  | Billing inquiry |

---

## ⚡ Features
- Greeting detection  
- Farewell detection  
- ML-based intent classification  
- Interactive chat in the console  

---

## 🚀 How to Run
1. Clone the repository:
```bash
git clone <repo-url>
cd customer-support-chatbot
