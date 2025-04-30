<html>
<body>
<!--StartFragment--><html><head></head><body><h2>FairBasket Wiki</h2>
<p>Welcome to the FairBasket project wiki! FairBasket is a <strong>decentralized marketplace</strong> for daily grocery items that connects farmers, retailers, and end customers in real time. This wiki will help you navigate the codebase, set up the project, and contribute effectively.</p>
<hr>
<h3>📋 Table of Contents</h3>
<ol>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#introduction">Introduction</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#key-features">Key Features</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#tech-stack">Tech Stack</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#architecture">Architecture</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#getting-started">Getting Started</a></p>
<ul>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#prerequisites">Prerequisites</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#installation">Installation</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#configuration">Configuration</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#running-the-app">Running the App</a></p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#usage-guide">Usage Guide</a></p>
<ul>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#customer-flow">Customer Flow</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#retailer-flow">Retailer Flow</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#farmer-flow">Farmer Flow</a></p>
</li>
</ul>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#api-reference">API Reference</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#folder-structure">Folder Structure</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#contributing">Contributing</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#roadmap">Roadmap</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#license">License</a></p>
</li>
</ol>
<hr>
<h2>Introduction</h2>
<p>FairBasket is a <strong>MERN-stack</strong> application designed to streamline grocery supply chains:</p>
<ul>
<li>
<p><strong>Farmers</strong> list produce directly.</p>
</li>
<li>
<p><strong>Retailers</strong> place bulk orders from farmers and manage inventory.</p>
</li>
<li>
<p><strong>Customers</strong> browse shops, order products, and track deliveries.</p>
</li>
</ul>
<p>Our mission is to reduce intermediaries, ensure fair pricing, and increase transparency in the grocery supply chain.</p>
<h2>Key Features</h2>
<ul>
<li>
<p>🏪 <strong>Multi-Role Access</strong>: Distinct dashboards for Farmers, Retailers, and Customers.</p>
</li>
<li>
<p>🔍 <strong>Geolocation Search</strong>: Find nearby shops and products with filtering (category, rating, organic, local).</p>
</li>
<li>
<p>📦 <strong>Real-Time Orders</strong>: Place, track, and manage short- and long-distance deliveries.</p>
</li>
<li>
<p>🤖 <strong>AI Recommendations</strong>: Image-based food recognition, recipe and ingredient suggestions via Gemini &amp; LangChain.</p>
</li>
<li>
<p>🔒 <strong>Authentication &amp; RBAC</strong>: Secure signup/login with Firebase/Auth0 and role-based permissions.</p>
</li>
<li>
<p>⚡ <strong>Offline Support</strong>: SQLite integration for intermittent connectivity.</p>
</li>
<li>
<p>📈 <strong>Analytics Dashboard</strong>: Retailers get insights on sales, inventory, and customer behavior.</p>
</li>
</ul>
<h2>Tech Stack</h2>

Layer | Technologies
-- | --
Frontend | React.js, Vite, TailwindCSS, shadcn UI
Backend | Node.js, Express, MongoDB, Mongoose
Authentication | Firebase Auth, Auth0
AI & ML | DeepSeek AI, YOLO, Gemini, LangChain
Local Storage | SQLite
DevOps | GitHub Actions, Heroku (or your choice)


<h2>Architecture</h2>
<pre><code class="language-mermaid">flowchart LR
  A[Farmer UI] --&gt;|List Product| B((API))
  C[Retailer UI] --&gt;|Order Products| B
  D[Customer UI] --&gt;|Buy Groceries| B
  B --&gt; E[MongoDB]
  B --&gt; F[AI &amp; ML Services]
  F --&gt; B
  B --&gt; G[SQLite (offline)]
</code></pre>
<h2>Getting Started</h2>
<h3>Prerequisites</h3>
<ul>
<li>
<p>Node.js (&gt;= v16)</p>
</li>
<li>
<p>npm or yarn</p>
</li>
<li>
<p>MongoDB Atlas account or local MongoDB</p>
</li>
<li>
<p>Firebase project</p>
</li>
</ul>
<h3>Installation</h3>
<pre><code class="language-bash"># Clone the repo
git clone https://github.com/&lt;your-org&gt;/fairbasket.git
cd fairbasket

# Install dependencies
npm install          # or yarn install
</code></pre>
<h3>Configuration</h3>
<ol>
<li>
<p><strong>Environment Variables</strong>: Copy <code inline="">.env.example</code> to <code inline="">.env</code> and fill in:</p>
<pre><code>PORT=5000
MONGO_URI=&lt;your-mongo-uri&gt;
FIREBASE_API_KEY=&lt;your-firebase-key&gt;
AUTH0_DOMAIN=&lt;your-auth0-domain&gt;
AUTH0_CLIENT_ID=&lt;your-auth0-client-id&gt;
</code></pre>
</li>
<li>
<p><strong>Firebase</strong>: Enable Authentication (Email/Password) and Firestore if used.</p>
</li>
<li>
<p><strong>Auth0</strong>: Configure callback and logout URLs.</p>
</li>
</ol>
<h3>Running the App</h3>
<pre><code class="language-bash"># Start backend
dotenv -e .env -- nodemon server.js

# Start frontend
npm run dev
</code></pre>
<p>Open <code inline="">http://localhost:3000</code> in your browser to see FairBasket.</p>
<h2>Usage Guide</h2>
<h3>Customer Flow</h3>
<ol>
<li>
<p>Sign up / log in.</p>
</li>
<li>
<p>Browse nearby shops using geolocation.</p>
</li>
<li>
<p>Filter products (category, organic, local).</p>
</li>
<li>
<p>Add items to cart and checkout.</p>
</li>
<li>
<p>Track delivery status in real time.</p>
</li>
</ol>
<h3>Retailer Flow</h3>
<ol>
<li>
<p>Register as retailer and verify shop.</p>
</li>
<li>
<p>View farmer listings and place bulk orders.</p>
</li>
<li>
<p>Manage inventory and update product status.</p>
</li>
<li>
<p>Access sales analytics dashboard.</p>
</li>
</ol>
<h3>Farmer Flow</h3>
<ol>
<li>
<p>Sign up as farmer and complete profile.</p>
</li>
<li>
<p>List new produce with details (price, organic flag, images).</p>
</li>
<li>
<p>Receive orders and prepare shipments.</p>
</li>
<li>
<p>Update order status and track deliveries.</p>
</li>
</ol>
<h2>API Reference</h2>
<p>See the <a href="https://chatgpt.com/c/docs/API.md">API documentation</a> for full endpoint details, request/response schemas, and examples.</p>
<h2>Folder Structure</h2>
<pre><code class="language-bash">fairbasket/
├── client/                 # React frontend
│   ├── src/
│   ├── public/
│   └── vite.config.js
├── server/                 # Express backend
│   ├── controllers/
│   ├── models/             # Mongoose schemas
│   ├── routes/
│   ├── utils/
│   └── server.js
├── docs/                   # Additional documentation
├── .env.example
├── package.json
└── README.md
</code></pre>
<h2>Contributing</h2>
<ol>
<li>
<p>Fork the repository.</p>
</li>
<li>
<p>Create a feature branch: <code inline="">git checkout -b feature/my-feature</code>.</p>
</li>
<li>
<p>Commit your changes: <code inline="">git commit -m "feat: add my feature"</code>.</p>
</li>
<li>
<p>Push to branch: <code inline="">git push origin feature/my-feature</code>.</p>
</li>
<li>
<p>Open a Pull Request.</p>
</li>
</ol>
<p>Please follow the <a href="https://chatgpt.com/c/CONTRIBUTING.md">Contributing Guidelines</a>.</p>
<h2>Roadmap</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Mobile app (React Native)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Payment gateway integration</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Advanced AI nutrition assistant</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Multi-language support (Bangla)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Offline-first PWA mode</p>
</li>
</ul>
<h2>License</h2>
<p>This project is licensed under the <a href="https://chatgpt.com/c/LICENSE">MIT License</a>.</p>
<hr>
<blockquote>
<p><em>Happy coding and fair trading!</em></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>## FairBasket Wiki

Welcome to the FairBasket project wiki! FairBasket is a **decentralized marketplace** for daily grocery items that connects farmers, retailers, and end customers in real time. This wiki will help you navigate the codebase, set up the project, and contribute effectively.

---

### 📋 Table of Contents

1. [[Introduction](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#introduction)](#introduction)
2. [[Key Features](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#key-features)](#key-features)
3. [[Tech Stack](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#tech-stack)](#tech-stack)
4. [[Architecture](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#architecture)](#architecture)
5. [[Getting Started](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#getting-started)](#getting-started)
   - [[Prerequisites](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#prerequisites)](#prerequisites)
   - [[Installation](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#installation)](#installation)
   - [[Configuration](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#configuration)](#configuration)
   - [[Running the App](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#running-the-app)](#running-the-app)
6. [[Usage Guide](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#usage-guide)](#usage-guide)
   - [[Customer Flow](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#customer-flow)](#customer-flow)
   - [[Retailer Flow](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#retailer-flow)](#retailer-flow)
   - [[Farmer Flow](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#farmer-flow)](#farmer-flow)
7. [[API Reference](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#api-reference)](#api-reference)
8. [[Folder Structure](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#folder-structure)](#folder-structure)
9. [[Contributing](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#contributing)](#contributing)
10. [[Roadmap](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#roadmap)](#roadmap)
11. [[License](https://chatgpt.com/c/68118c43-0e48-8010-be05-11ea7aca5ef0#license)](#license)

---

## Introduction

FairBasket is a **MERN-stack** application designed to streamline grocery supply chains:
- **Farmers** list produce directly.
- **Retailers** place bulk orders from farmers and manage inventory.
- **Customers** browse shops, order products, and track deliveries.

Our mission is to reduce intermediaries, ensure fair pricing, and increase transparency in the grocery supply chain.

## Key Features

- 🏪 **Multi-Role Access**: Distinct dashboards for Farmers, Retailers, and Customers.
- 🔍 **Geolocation Search**: Find nearby shops and products with filtering (category, rating, organic, local).
- 📦 **Real-Time Orders**: Place, track, and manage short- and long-distance deliveries.
- 🤖 **AI Recommendations**: Image-based food recognition, recipe and ingredient suggestions via Gemini & LangChain.
- 🔒 **Authentication & RBAC**: Secure signup/login with Firebase/Auth0 and role-based permissions.
- ⚡ **Offline Support**: SQLite integration for intermittent connectivity.
- 📈 **Analytics Dashboard**: Retailers get insights on sales, inventory, and customer behavior.

## Tech Stack

| Layer           | Technologies                            |
|-----------------|-----------------------------------------|
| Frontend        | React.js, Vite, TailwindCSS, shadcn UI  |
| Backend         | Node.js, Express, MongoDB, Mongoose     |
| Authentication  | Firebase Auth, Auth0                    |
| AI & ML         | DeepSeek AI, YOLO, Gemini, LangChain    |
| Local Storage   | SQLite                                  |
| DevOps          | GitHub Actions, Heroku (or your choice) |

## Architecture

```mermaid
flowchart LR
  A[Farmer UI] -->|List Product| B((API))
  C[Retailer UI] -->|Order Products| B
  D[Customer UI] -->|Buy Groceries| B
  B --> E[MongoDB]
  B --> F[AI & ML Services]
  F --> B
  B --> G[SQLite (offline)]
```  

## Getting Started

### Prerequisites

- Node.js (>= v16)
- npm or yarn
- MongoDB Atlas account or local MongoDB
- Firebase project

### Installation

```bash
# Clone the repo
git clone https://github.com/<your-org>/fairbasket.git
cd fairbasket

# Install dependencies
npm install          # or yarn install
```

### Configuration

1. **Environment Variables**: Copy `.env.example` to `.env` and fill in:
   ```
   VITE_FIREBASE_API_KEY=***************
   VITE_FIREBASE_AUTH_DOMAIN=************
   VITE_FIREBASE_PROJECT_ID=*************
   VITE_FIREBASE_STORAGE_BUCKET=****************
   VITE_FIREBASE_MESSAGING_SENDER_ID=*************
   VITE_FIREBASE_APP_ID=*****************
   VITE_FIREBASE_MEASUREMENT_ID=********
   VITE_API_BASE_URL=*****************

2. **Firebase**: Enable Authentication (Email/Password) and Firestore if used.
3. **Auth0**: Configure callback and logout URLs.

### Running the App

```bash
# Start backend
dotenv -e .env -- nodemon server.js

# Start frontend
npm run dev
```  

Open `http://localhost:3000` in your browser to see FairBasket.

## Usage Guide

### Customer Flow

1. Sign up / log in.
2. Browse nearby shops using geolocation.
3. Filter products (category, organic, local).
4. Add items to cart and checkout.
5. Track delivery status in real time.

### Retailer Flow

1. Register as retailer and verify shop.
2. View farmer listings and place bulk orders.
3. Manage inventory and update product status.
4. Access sales analytics dashboard.

### Farmer Flow

1. Sign up as farmer and complete profile.
2. List new produce with details (price, organic flag, images).
3. Receive orders and prepare shipments.
4. Update order status and track deliveries.

## API Reference

See the [[API documentation](https://chatgpt.com/c/docs/API.md)](docs/API.md) for full endpoint details, request/response schemas, and examples.

## Folder Structure

```bash
fairbasket/
├── client/                 # React frontend
│   ├── src/
│   ├── public/
│   └── vite.config.js
├── server/                 # Express backend
│   ├── controllers/
│   ├── models/             # Mongoose schemas
│   ├── routes/
│   ├── utils/
│   └── server.js
├── docs/                   # Additional documentation
├── .env.example
├── package.json
└── README.md
```

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/my-feature`.
3. Commit your changes: `git commit -m "feat: add my feature"`.
4. Push to branch: `git push origin feature/my-feature`.
5. Open a Pull Request.

Please follow the [[Contributing Guidelines](https://chatgpt.com/c/CONTRIBUTING.md)](CONTRIBUTING.md).

## Roadmap

- [ ] Mobile app (React Native)
- [ ] Payment gateway integration
- [ ] Advanced AI nutrition assistant
- [ ] Multi-language support (Bangla)
- [ ] Offline-first PWA mode

## License

This project is licensed under the [[MIT License](https://chatgpt.com/c/LICENSE)](LICENSE).

---

> _Happy coding and fair trading!_