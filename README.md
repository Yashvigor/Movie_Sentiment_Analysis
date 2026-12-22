# 🎬 CineSentiment – AI-Powered Movie Sentiment Analysis

CineSentiment is a full-stack movie sentiment analysis platform that analyzes audience reviews and transforms them into meaningful insights through Natural Language Processing (NLP) and interactive data visualizations.

The platform allows users to discover movies, retrieve real-time movie information, analyze audience opinions, and explore sentiment distributions through a modern, cinematic dashboard.

It classifies movie reviews into three sentiment categories: **Positive, Negative, and Neutral**, helping users understand audience reactions and overall movie perception.

---

## 🌐 Project Overview

CineSentiment combines movie discovery, review analysis, user authentication, and data visualization into a centralized platform.

Users can search for movies, view detailed information retrieved through the OMDB API, and explore sentiment analytics generated using a custom rule-based NLP engine.

The platform also provides personalized analysis history, user profiles, and an administrator dashboard for monitoring platform activity and analytical insights.

## ✨ Key Features

### 🔐 1. Multi-Role Authentication
- Secure user registration and login.
- JWT-based authentication and session management.
- Role-based access for standard users and administrators.
- Protected API routes and personalized user profiles.

### 🧠 2. Custom NLP Sentiment Analysis
- Custom lexicon-based sentiment classification engine.
- Text preprocessing and tokenization.
- Handles negations such as *"not good"* and *"not interesting"*.
- Recognizes intensifiers such as *"really good"* and *"extremely bad"*.
- Classifies reviews as Positive, Negative, or Neutral.
- Generates sentiment statistics for each movie.

### 🎬 3. Real-Time Movie Information
- Movie search using titles.
- OMDB API integration.
- Retrieves movie posters, ratings, release years, runtime, cast, genre, and plot details.
- Displays movie information alongside sentiment analytics.

### 📊 4. Interactive Analytics Dashboard
- Interactive charts powered by Recharts.
- Pie charts for sentiment distribution.
- Bar charts for comparative sentiment insights.
- Line charts for sentiment trends.
- Visual summaries of audience reactions.

### ☁️ 5. Keyword Cloud
- Identifies frequently occurring words in movie reviews.
- Groups keywords based on positive and negative sentiment.
- Provides an additional perspective on audience opinions.

### 👤 6. User Profile & Analysis History
- Personalized user profiles.
- Stores previously analyzed movies.
- Maintains historical sentiment analysis records.
- Allows users to revisit their previous analyses.

### 🛡️ 7. Administrator Dashboard
- Dedicated administrator interface.
- Platform activity and user-related metrics.
- Overview of sentiment analysis statistics.
- Analytical insights into platform performance.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS v4 |
| Animations | Framer Motion |
| Icons | Lucide React |
| Data Visualization | Recharts |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT |
| Password Security | bcryptjs |
| API Integration | Axios, OMDB API |
| DOM Parsing | Cheerio |

---

## 📁 Project Structure

```text
CineSentiment/
│
├── Backend/
│   ├── config/
│   │   └── Database connection configuration
│   │
│   ├── controllers/
│   │   └── Authentication, movie and review controllers
│   │
│   ├── middleware/
│   │   └── Authentication and authorization middleware
│   │
│   ├── models/
│   │   └── User, SearchLog and Analysis schemas
│   │
│   ├── routes/
│   │   └── Authentication, movie and review routes
│   │
│   ├── reviewsData.js
│   ├── sentiment.js
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── Frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── Reusable UI components
│   │   │
│   │   ├── context/
│   │   │   └── Authentication state management
│   │   │
│   │   ├── pages/
│   │   │   └── Application pages and dashboards
│   │   │
│   │   ├── services/
│   │   │   └── API integration and Axios services
│   │   │
│   │   ├── App.jsx
│   │   └── index.css
│   │
│   ├── package.json
│   └── index.html
│
└── README.md
```

---

## ⚙️ Getting Started

Follow these instructions to set up and run CineSentiment locally.

### Prerequisites

Make sure the following software and services are available:

- **Node.js:** Version 18 or higher.
- **npm:** Node Package Manager.
- **MongoDB:** Local MongoDB installation or MongoDB Atlas account.
- **OMDB API Key:** Required for retrieving movie information.

Useful resources:

- [Node.js](https://nodejs.org/)
- [MongoDB Atlas](https://www.mongodb.com/atlas)
- [OMDB API](https://www.omdbapi.com/)

### 1. Clone the Repository

```bash
git clone https://github.com/Yashvigor/Movie_Sentiment_Analysis.git
```

### 2. Navigate to the Project

```bash
cd Movie_Sentiment_Analysis
```

### 3. Backend Setup

Navigate to the backend directory:

```bash
cd Backend
```

Install the required dependencies:

```bash
npm install
```

Create a `.env` file inside the `Backend` directory and configure the following environment variables:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
OMDB_API_KEY=your_omdb_api_key
```

Replace the placeholder values with your actual credentials.

Start the backend development server:

```bash
npm run dev
```

The backend server will run on:

```text
http://localhost:5000
```

### 4. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd Movie_Sentiment_Analysis/Frontend
```

Install frontend dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Vite will display the local development URL in the terminal, generally:

```text
http://localhost:5173
```

Open the URL in your browser to access CineSentiment.

---

## 🔌 API Documentation

The backend exposes RESTful API endpoints for authentication, movie discovery, and sentiment analysis.

### Authentication Routes

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/auth/register` | Register a new user | Public |
| POST | `/api/auth/login` | Authenticate a user | Public |
| GET | `/api/auth/me` | Retrieve logged-in user details | Protected |

### Movie Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/movies/search?q=title` | Search movies by title |
| GET | `/api/movies/:imdbId` | Retrieve movie information |
| GET | `/api/movies/trending` | Retrieve trending movie listings |

### Review & Sentiment Routes

| Method | Endpoint | Description | Access |
|---|---|---|---|
| GET | `/api/reviews/:imdbId` | Retrieve review sentiment analytics | As configured |
| GET | `/api/reviews/history` | Retrieve previous analyses | Protected |

**Note:** Protected endpoints require a valid JWT authentication token. Access permissions depend on the configured backend middleware.

---

## 🧠 How Sentiment Analysis Works

CineSentiment uses a custom rule-based NLP approach to evaluate audience reviews.

The analysis process consists of the following stages:

1. **Review Input:** Collects movie reviews for sentiment evaluation.
2. **Text Preprocessing:** Processes review text and prepares it for analysis.
3. **Tokenization:** Splits sentences into individual words or tokens.
4. **Lexicon Matching:** Identifies positive and negative words using a predefined sentiment dictionary.
5. **Negation Handling:** Adjusts sentiment interpretation when negation words are encountered.
6. **Intensifier Handling:** Modifies sentiment scores based on intensity-related words.
7. **Classification:** Determines the final sentiment category.
8. **Visualization:** Presents aggregated sentiment results through interactive charts and keyword visualizations.

### Sentiment Categories

| Category | Description |
|---|---|
| 🟢 Positive | Reviews expressing favorable opinions |
| 🔴 Negative | Reviews expressing unfavorable opinions |
| 🟡 Neutral | Reviews expressing balanced or non-opinionated views |

---

## 🔐 Security Implementation

Security is an important part of CineSentiment's backend architecture.

- **Password Hashing:** Uses bcryptjs to securely hash user passwords.
- **JWT Authentication:** Protects sensitive API routes through token-based authentication.
- **Role-Based Authorization:** Restricts administrative functionality to authorized administrators.
- **Database Security:** Uses Mongoose schemas and structured database queries.
- **Environment Variables:** Keeps API keys, database credentials, and secret keys outside source code.
- **Protected Routes:** Prevents unauthorized access to user-specific resources.

**Important:** Never commit your actual `.env` file or expose database credentials, API keys, or JWT secrets in a public repository.

---

## 🚀 Future Enhancements

Potential improvements for future versions include:

- Integration of advanced machine learning-based sentiment classification.
- Multilingual movie review analysis.
- Aspect-based sentiment analysis for acting, direction, story, and cinematography.
- More advanced audience sentiment trend analysis.
- Movie recommendations based on audience sentiment.
- Exportable sentiment analysis reports.

---

## 👨‍💻 Developer

**Yashvi Gor**

B.Tech Computer Engineering Student

GitHub: [@Yashvigor](https://github.com/Yashvigor)

---

## 📄 License

This project is developed for educational and academic purposes. Licensing terms can be added as required.

---

⭐ If you find CineSentiment interesting, consider starring the repository on GitHub!
