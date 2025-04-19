## Local Development

### Prerequisites
- Node.js 18+
- MongoDB 6.0+
- Docker (optional)

### Installation
```bash
git clone https://github.com/your-repo/chat-app.git
cd chat-app
npm install
echo "MONGODB_URI=mongodb://localhost:27017/chatdb" > .env
npm start
```

### Docker Setup
```bash
docker compose up --build
# Access at http://localhost:4000
```