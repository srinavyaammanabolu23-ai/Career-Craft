# Career Craft

**Where careers are crafted, not chosen.**

Career Craft is a full-stack career guidance project designed to help students explore career directions, organise their skills and prepare for job applications.

[Frontend deployment](https://career-craft-beta.vercel.app) (availability may depend on the hosting service)

## Project overview

Students often need to coordinate career assessments, skill development and interview preparation across multiple resources. Career Craft brings these workflows into one application.

## Features and current status

- Account registration and sign-in with password hashing and JWT-based sessions.
- Career assessment, career path and skill-tree modules.
- Resume and cover-letter modules for job preparation.
- Interview practice, job and learning resource sections.
- Groq-powered chat endpoint for AI-assisted guidance.

This is an evolving student project. Some guidance and resource features are still being refined; the deployment link is not a guarantee that every feature is live.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Authentication | bcryptjs, JSON Web Tokens |
| AI integration | Groq SDK |

## Repository structure

```text
Career-Craft/
├── frontend/       # Browser interface and assets
├── config/         # Database connection
├── middleware/     # Authentication middleware
├── models/         # Mongoose data models
├── routes/         # Express API modules
├── server.js       # Backend entry point
└── package.json
```

## Run locally

Requirements: Node.js, npm and access to a MongoDB instance.

1. Clone the repository and enter the project directory.

   ```bash
   git clone https://github.com/srinavyaammanabolu23-ai/Career-Craft.git
   cd Career-Craft
   npm install
   ```

2. Create a private `.env` file in the project root. Use your own credentials.

   ```dotenv
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_long_random_secret
   GROQ_API_KEY=your_groq_api_key
   PORT=5000
   ```

3. Start the backend: `npm start`. The backend root endpoint can be checked at `http://localhost:5000/`.

4. Serve the `frontend/` directory using a local web server. Check the frontend API base URL to ensure it points to your running backend.

Never upload real keys or database credentials to GitHub.

## API overview

| Route group | Purpose |
| --- | --- |
| `/api/auth` | Registration, login and user profile |
| `/api/assessment`, `/api/path`, `/api/skilltree` | Career and skills workflows |
| `/api/resume`, `/api/coverletter` | Application preparation |
| `/api/interview`, `/api/jobs` | Interview and job resources |
| `/api/ai/chat` | AI-assisted chat |

## Next steps

- Improve career and learning recommendations with validated data.
- Add screenshots and a short walkthrough of the main user flows.
- Add automated tests and verify the deployed frontend/backend integration.

## Learning outcomes

This project explores connecting a browser interface to REST APIs, storing user records with MongoDB, implementing authentication and integrating AI into a practical career guidance workflow.
