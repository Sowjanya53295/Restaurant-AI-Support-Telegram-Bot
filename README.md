# 🍽️ Restaurant AI Support Telegram Bot

An AI-powered restaurant customer support automation system built using **n8n, Telegram, Google Sheets, and Large Language Models (LLMs)**.

The bot automates customer interactions by answering menu enquiries, handling table reservation requests, tracking orders, managing complaints, and remembering previous conversations.

## 🚀 Project Overview

The Restaurant AI Support Bot acts as a virtual customer support assistant for a restaurant.

Customers can interact with the bot through Telegram using natural language. The AI Agent understands customer requests, retrieves information from Google Sheets, and uses connected tools to perform relevant actions.

## ✨ Key Features

- **AI-Powered Customer Support:** Understands and responds to customer messages.
- **Menu Lookup:** Retrieves menu items, prices, categories, and availability from Google Sheets.
- **Table Reservations:** Collects reservation details and stores booking requests with Pending status.
- **Order Tracking:** Retrieves order information and delivery status using Order IDs.
- **Human Escalation:** Creates complaint tickets with priority levels.
- **Conversation Memory:** Remembers relevant customer information across messages.
- **Unknown Order Handling:** Handles invalid Order IDs without generating false information.
- **Unavailable Item Handling:** Prevents the bot from inventing menu items or prices.
- **Telegram Integration:** Provides a conversational interface for customers.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Telegram Bot API | Customer communication |
| AI Agent | Natural language understanding and decision-making |
| Groq | LLM inference |
| OpenAI GPT-OSS 20B (Groq-hosted) | AI language model |
| Google Sheets | Database and record management |
| Simple Memory | Conversation context |
| JavaScript Expressions | Dynamic data mapping |

## 🏗️ System Architecture

```text
Customer
   |
   v
Telegram Bot
   |
   v
Telegram Trigger
   |
   v
n8n AI Agent
   |
   +---- Groq Chat Model
   |
   +---- Simple Memory
   |
   +---- Menu Lookup Tool
   |
   +---- Reservations Tool
   |
   +---- Order Tracking Tool
   |
   +---- Human Escalation Tool
   |
   v
Google Sheets Database
   |
   v
Telegram Response
   |
   v
Customer
```

## 📊 Google Sheets Database

The project uses Google Sheets as its data storage layer.

### 1. Menu

Stores restaurant menu information.

- Item_ID
- Item_Name
- Category
- Price
- Availability

### 2. Reservations

Stores customer reservation requests.

- Reservation_ID
- Customer_Name
- Phone
- Reservation_Date
- Reservation_Time
- Guests
- Special_Requests
- Booking_Status
- Created_At

### 3. Orders

Stores customer order information.

- Order_ID
- Customer_Name
- Phone
- Items
- Total_Amount
- Order_Status
- Order_Date
- Estimated_Delivery

### 4. Escalations

Stores customer complaints and support requests.

- Ticket_ID
- Customer_Name
- Telegram_Chat_ID
- Issue_Type
- Description
- Priority
- Status
- Created_At

## 🧪 Test Scenarios

| Test Scenario | Expected Behavior |
|---|---|
| Menu enquiry | Display menu and prices |
| Table reservation | Save request with Pending status |
| Order tracking | Retrieve order details |
| Customer complaint | Create escalation ticket |
| Conversation memory | Recall previous conversation |
| Invalid Order ID | Display order not found |
| Unavailable food item | Explain item is not on menu |

**Testing status:** All 7 conversational test scenarios passed during initial testing.

## ⚙️ Workflow Setup

1. Create a Telegram bot using BotFather.
2. Set up an n8n Cloud account.
3. Configure Telegram credentials in n8n.
4. Connect a Groq Chat Model to the AI Agent.
5. Configure Simple Memory using the Telegram Chat ID.
6. Create the Google Sheets database with Menu, Reservations, Orders, and Escalations tabs.
7. Connect the Google Sheets tools to the AI Agent.
8. Configure Telegram Send Message to return AI responses.
9. Activate the workflow and test the bot.

## 🔐 Security Considerations

- Store API credentials securely in n8n credentials.
- Never expose Telegram bot tokens or API keys in workflow exports.
- Do not commit personal customer information.
- Use sanitized sample data for demonstrations.
- Restrict access to the Google Sheets database.

## ⚠️ Current Limitations

- Reservation requests are stored as Pending; actual table availability must be verified by restaurant staff.
- Order tracking depends on records available in Google Sheets.
- Human escalation currently records complaints; automatic staff notifications require an additional notification workflow.
- Google Sheets is suitable for this prototype, but a production system would benefit from a dedicated database.

## 🔮 Future Enhancements

- Automatic Telegram notifications for restaurant administrators.
- Real-time table availability checking.
- Online ordering and payment integration.
- AI voice-based restaurant support.
- Admin dashboard for managing orders and reservations.
- WhatsApp integration.
- Advanced analytics and reporting.

## 👩‍💻 Author

**Mandadapu Sowjanya**

B.Tech – Computer Science and Engineering

Project: Restaurant AI Support Telegram Bot

## ⭐ Conclusion

This project demonstrates how AI Agents, LLMs, workflow automation, API integrations, and structured data storage can be combined to build an automated customer support solution for restaurants.
