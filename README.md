1️⃣ Title Page
Project Title:
AI Powered Customer Support System for E-Commerce
________________________________________
2️⃣ Abstract
E-commerce platforms receive thousands of customer support queries every day related to tracking orders, refund issues, product return policies, product recommendations, and general FAQs. Manual support becomes costly and slow.
It is an AI-powered customer support system that uses:
•	NLP for intent understanding
•	Retrieval-Augmented Generation (RAG) for accurate policy responses
•	HuggingFace LLMs for natural conversation
•	MySQL for personalized responses
•	Secure user authentication
•	Order history & cart management
•	Sentiment-aware interaction
The chatbot assists customers 24/7, reduces human support load, provides instant and accurate responses, and improves user satisfaction — making it a scalable and practical e-commerce automation solution.
________________________________________
3️⃣ Introduction
Online shopping has become mainstream—customers expect instant help for:
•	Tracking orders
•	Refund / Cancellation
•	Product queries
•	Warranty / Shipping / Payment support
Traditional customer service has limitations:
•	Long waiting time
•	High manpower cost
•	Human errors
AI-driven chatbots solve this problem through:
•	Intelligent automation
•	Personalized assistance
•	Fast & accurate information retrieval
enhances customer experience while reducing support overhead.
________________________________________
4️⃣ Problem Definition
✔ Customers face delays in resolving product/order issues.
✔ Support staff struggle to handle high volume requests.
✔ Generic chatbots cannot handle:
→ Personal order data
→ Refund eligibility checks
→ Dynamic product search
→ Policy-based responses
Goal → Build one AI chatbot that handles both personalized and generic queries efficiently
________________________________________
5️⃣ System Objectives
Objective	Status
AI-based intelligent support	✔
Secure login required for personalized queries	✔
Live product recommendations	✔
Tracks user order details	✔
RAG-based accurate FAQ responses	✔
Sentiment-aware handling	✔
Stores ticket conversation in DB	✔
________________________________________
6️⃣ Features & Use Cases
🔹 Core Use Cases
1.	Order Tracking
2.	Refund/Cancellation Assistance
3.	FAQ Answering (Shipping, Warranty, Payment, Policy)
4.	Product Recommendations
5.	Sentiment Detection
6.	Ticket Summarization
7.	Add to Cart & View Cart
8.	User Authentication (Sign Up / Sign In)
🔹 Additional Use Cases
9.	Smart product search
10.	Chat History Logs
11.	User-specific order security
➡ Bot prevents seeing others’ orders
________________________________________
7️⃣ System Architecture
User → UI (Web App) → Flask Backend → Intent Classifier
          ↓                       ↓
     Login/User DB          Personalized Queries  → MySQL
          ↓                       ↓
    Public Queries → RAG → Vector DB (Chroma)
          ↓
   AI Response Gen → HuggingFace LLM → Frontend Chat UI
________________________________________
8️⃣ Technology Stack
Layer	Tools Used
Frontend	HTML, CSS, JavaScript
Backend	Python Flask
AI NLP	HuggingFace Transformer + ChromaDB RAG
DB	MySQL (Customer, Orders, Products, Tickets, Cart)
Authentication	Session-based Secure Login
Hosting	Localhost / Cloud ready
________________________________________
9️⃣ Database Design (ERD + Schema)
ER Diagram
Customer 1---∞ Order 1---∞ OrderItem ∞---1 Product
Customer 1---∞ Ticket
Customer 1---∞ CartItem ∞---1 Product
Tables
•	customers(id, name, email, phone, password_hash)
•	orders(id, order_code, customer_id, date, status, delivery_date)
•	order_items(id, order_id, product_id, qty, price)
•	products(id, name, description, price, stock, rating, image_url, category)
•	tickets(id, customer_id, sentiment, summary, conversation)
•	cart_items(id, customer_id, product_id, quantity)
________________________________________
🔟 Module Descriptions
Module	Description
Authentication	Login/Signup with hashed passwords
Chatbot	NLP intent detection and response generation
RAG Layer	Accurate FAQ answers from policies
Orders Module	Tracks order status, refund eligibility
Recommendation Module	Search + filter products
Ticketing System	Logs chat tickets automatically
Cart Module	Add/view/delete products in cart
Chat Analytics	Stores conversation for history
________________________________________
1️⃣1️⃣ UI Design Screens
✔ Login Page
✔ Signup Page
✔ Home Page with Ecommerce Theme
✔ Floating Glowing Chatbot UI
✔ Orders Page
✔ Cart Page
✔ Chat History Page
(Include your screenshots here)
________________________________________
1️⃣2️⃣ Workflow Diagrams
Chatbot Flow
User Message → Intent Detection →
→ If Personalized → DB Query
→ If FAQ → Vector Search (RAG)
→ LLM Generation → Response →
→ Save to Chat History
Authentication Flow
Signup → Store encrypted password
Signin → Verify password hash → Session created
________________________________________
1️⃣3️⃣ Algorithms Used
Algorithm	Usage
Transformer LLM (HF)	Natural language reply
Semantic Vector Search (ChromaDB)	FAQ retrieval
Sentiment Analysis	Emotion-based responses
Refund Eligibility Rule Engine	Business validation
Collaborative Keyword Filtering	Product search & recommendation
Summarization (LLM)	Ticket creation
________________________________________
1️⃣4️⃣ Testing & Results
Test Case	Expected	Result
Order tracking	Show order status	✔ Passed
Refund check	Correct business rule applied	✔ Passed
Product Queries	Correct items filtered	✔ Passed
Security	User cannot track others' orders	✔ Passed
Login/Auth	Only verified users get access	✔ Passed
Bot results match database & policy documents → High accuracy
________________________________________
1️⃣5️⃣ Conclusion
System successfully:
✔ Automates customer support
✔ Improves response accuracy using AI
✔ Reduces manual agent load
✔ Supports secure personalized responses
✔ Enhances product discovery experience
It fulfills the needs of modern e-commerce systems.
________________________________________
1️⃣6️⃣ Future Enhancements
🚀 Add voice bot integration
🚀 Live delivery tracking map
🚀 Multi-language support
🚀 Admin dashboard with analytics
🚀 Real-time human agent takeover
🚀 WhatsApp/Instagram integration
🚀 Generative product descriptions | competitor comparison
________________________________________
1️⃣7️⃣ References
•	HuggingFace Transformers Documentation
•	ChromaDB Vector Store
•	Flask Framework Docs
•	SQLAlchemy ORM Docs
•	AWS S3 / Online E-Commerce UI Inspiration
•	Research Papers on NLP Chatbots & RAG
________________________________________
1️⃣8️⃣ Appendix
➤ SQL Insert Scripts
(Already provided in development phase — attach here)
➤ Sample Queries for Testing
•	Track order ORD1001
•	Recommend mobiles under 20000
•	I need a refund
•	Do you deliver to Hyderabad?
•	Warranty for mobiles?
➤ Screenshots of app output
(Attach chatbot UI + Orders page + Login + Signup)

