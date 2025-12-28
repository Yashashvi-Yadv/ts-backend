# Express Backend with TypeScript & Nodemon 🚀

A clean and stable backend setup using **Express**, **TypeScript**, and **Nodemon**.  
Perfect for MERN projects, APIs, and scalable applications.

---

## 📦 Tech Stack

- Node.js
- Express.js
- TypeScript
- Nodemon
- ts-node
- dotenv
- CORS
- Cookie Parser
- MongoDB (optional, ready to integrate)

---

## 📁 Project Structure

express-ts-backend/
│
├── src/
│ ├── app.ts
│ ├── server.ts
│
├── nodemon.json
├── tsconfig.json
├── package.json
├── .env
└── README.md

yaml
Copy code

---

## ⚙️ Installation & Setup

### 1️⃣ Create Project
```bash
mkdir express-ts-backend
cd express-ts-backend
npm init -y
2️⃣ Install Dependencies
Runtime dependencies
bash
Copy code
npm install express cors dotenv cookie-parser jsonwebtoken mongoose
Dev dependencies
bash
Copy code
npm install -D typescript ts-node nodemon @types/node @types/express @types/cors @types/cookie-parser
3️⃣ Initialize TypeScript
bash
Copy code
npx tsc --init
Replace tsconfig.json with:

json
Copy code
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "rootDir": "./src",
    "outDir": "./dist",
    "moduleResolution": "node",
    "esModuleInterop": true,
    "strict": true,
    "skipLibCheck": true
  }
}
4️⃣ Nodemon Configuration
Create nodemon.json:

json
Copy code
{
  "watch": ["src"],
  "ext": "ts",
  "ignore": ["dist"],
  "exec": "ts-node src/server.ts"
}
5️⃣ Environment Variables
Create .env file:

env
Copy code
PORT=5000
🧠 Source Code
src/app.ts
ts
Copy code
import express, { Application } from "express";
import cors from "cors";
import cookieParser from "cookie-parser";

const app: Application = express();

app.use(cors());
app.use(express.json());
app.use(cookieParser());

app.get("/", (_req, res) => {
  res.send("Express + TypeScript + Nodemon 🚀");
});

export default app;
src/server.ts
ts
Copy code
import dotenv from "dotenv";
import app from "./app";

dotenv.config();

const PORT = process.env.PORT || 5000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
▶️ Scripts
Add this to package.json:

json
Copy code
"scripts": {
  "dev": "nodemon",
  "build": "tsc",
  "start": "node dist/server.js"
}
🚀 Run the Server
Development
bash
Copy code
npm run dev
Production
bash
Copy code
npm run build
npm start
✅ Features
Hot reload with Nodemon

Full TypeScript support

Clean folder structure

Ready for JWT Authentication

Ready for MongoDB

No ES module errors

No TypeScript import issues

🔐 Next Improvements (Optional)
JWT Authentication

Role-based Access (Admin / Teacher / Student)

MongoDB Integration

Repository Pattern

API Versioning

📄 License
MIT License

💡 Author
Built for scalable MERN applications with TypeScript.

yaml
Copy code

---

If you want, next I can:
- ✅ Add **JWT Authentication README**
- ✅ Add **MongoDB + Mongoose setup**
- ✅ Convert this into **clean architecture / microservice-ready backend**

Just say **next** 🚀






