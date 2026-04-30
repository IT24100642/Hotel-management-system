# CHANWAY Hotel System

Full-stack hotel management platform with React frontend, Node.js backend, and supporting services.

## Project Structure

```text
chanway-hotel-system/
├── client/                 # React frontend
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/       # API client
│   │   ├── hooks/
│   │   ├── context/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .gitignore
│   └── package.json
├── server/                 # Node.js backend
│   ├── config/             # DB and app config
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── app.js              # Express app wiring
│   ├── server.js           # Runtime entry point
│   ├── .gitignore
│   └── package.json
├── customer-service/
├── room-service/
├── reservation-service/
├── restaurant-service/
├── staff-service/
├── review-service/
├── ml-service/
├── .gitignore
├── package.json
└── README.md
```

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB
- Python 3.10+ (for `ml-service`)

### Client
```bash
cd client
npm install
npm run dev
```

### Server
```bash
cd server
npm install
npm run dev
```

### ML Service (optional)
```bash
cd ml-service
pip install -r requirements.txt
python app.py
```
