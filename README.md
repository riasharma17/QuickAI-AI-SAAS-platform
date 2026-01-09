# QuickAI

QuickAI is an AI-powered content creation platform that allows users to generate articles, blog titles, images, and resume reviews using OpenAI/Gemini APIs. It includes premium features, Clerk authentication, and Cloudinary integration for image management.

The project is divided into two main folders:

- `client/` → React frontend
- `server/` → Node.js backend with Express

---

## 🔹 Features

- User authentication with [Clerk](https://clerk.com/)
- AI content generation:
  - Articles
  - Blog titles
  - Image generation
  - Resume review
- Premium subscription features
- Cloudinary integration for image uploads
- PostgreSQL database using [Neon](https://neon.tech/)

---

## 🔹 Tech Stack

**Frontend:**

- React 19
- Tailwind CSS
- React Router
- Vite

**Backend:**

- Node.js & Express
- Clerk (Authentication)
- OpenAI / Gemini API (AI content)
- Cloudinary (image management)
- PostgreSQL (Neon serverless)

---

## 🔹 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/QuickAI.git
cd QuickAI
2. Setup Backend
bash
Copy code
cd server
npm install
Create a .env file in the server/ folder:

env
Copy code
PORT=5000
OPENAI_API_KEY=sk-XXXX
CLERK_PUBLISHABLE_KEY=pk-XXXX
CLERK_SECRET_KEY=sk-XXXX
CLIPDROP_API_KEY=xxxx
DATABASE_URL=postgres://username:password@host:port/dbname
CLOUDINARY_CLOUD_NAME=xxxx
CLOUDINARY_API_KEY=xxxx
CLOUDINARY_API_SECRET=xxxx
Start the backend:

bash
Copy code
npm run server
3. Setup Frontend
bash
Copy code
cd ../client
npm install
npm run dev
The frontend will be available at http://localhost:5173.

🔹 Folder Structure
bash
Copy code
QuickAI/
├── client/      # React frontend
├── server/      # Node.js backend
├── .gitignore
└── README.md
🔹 Deployment
You can deploy the frontend and backend on Vercel or other hosting providers.

Make sure to set all environment variables in the deployment platform.

🔹 Contributing
Fork the repository

Create your branch (git checkout -b feature-name)

Commit your changes (git commit -m 'Add feature')

Push to the branch (git push origin feature-name)

Open a Pull Request

🔹 License
MIT License

🔹 Contact
Developer: Riya Sharma

Email: riasharma171215@gmail.com

