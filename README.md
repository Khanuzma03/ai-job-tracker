ai-job-tracker/
│
├── backend/
│   ├── server.js
│   ├── ai/
│   │   ├── matcher.js        # LangChain job matching
│   │   ├── assistant.js      # LangGraph AI assistant
│   │   └── graph.js
│   ├── data/
│   │   ├── jobs.json
│   │   └── applications.json
│   ├── routes/
│   │   ├── jobs.js
│   │   ├── resume.js
│   │   └── assistant.js
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── api.js
│   │   ├── components/
│   │   │   ├── JobCard.jsx
│   │   │   ├── Filters.jsx
│   │   │   └── ChatAssistant.jsx
│   └── package.json
│
└── README.md
2️⃣ Backend Setup (Node + Fastify)
backend/package.json
{
  "name": "ai-job-tracker-backend",
  "type": "module",
  "dependencies": {
    "fastify": "^4.26.0",
    "dotenv": "^16.4.0",
    "langchain": "^0.1.36",
    "@langchain/openai": "^0.0.14",
    "@langchain/langgraph": "^0.0.22"
  }
}
backend/.env.example
OPENAI_API_KEY=your_key_here
backend/server.js
import Fastify from "fastify";
import dotenv from "dotenv";
import jobsRoutes from "./routes/jobs.js";
import assistantRoutes from "./routes/assistant.js";

dotenv.config();

const app = Fastify({ logger: true });

app.register(jobsRoutes, { prefix: "/jobs" });
app.register(assistantRoutes, { prefix: "/assistant" });

app.listen({ port: 3001 }, () => {
  console.log("Backend running on http://localhost:3001");
});
3️⃣ LangChain – Job Matching (MANDATORY)
backend/ai/matcher.js
import { ChatOpenAI } from "@langchain/openai";
import { PromptTemplate } from "langchain/prompts";

const model = new ChatOpenAI({
  modelName: "gpt-4o-mini",
  temperature: 0
});

const prompt = new PromptTemplate({
  template: `
Resume:
{resume}

Job Description:
{job}

Give a match score from 0 to 100 and a short reason.
Respond in JSON:
{{
  "score": number,
  "reason": string
}}
`,
  inputVariables: ["resume", "job"]
});

export async function matchJob(resumeText, jobText) {
  const chain = prompt.pipe(model);
  const response = await chain.invoke({
    resume: resumeText,
    job: jobText
  });

  return JSON.parse(response.content);
}
4️⃣ Jobs API (with Match Score)
backend/routes/jobs.js
import fs from "fs";
import { matchJob } from "../ai/matcher.js";

export default async function (app) {
  app.get("/", async () => {
    const jobs = JSON.parse(fs.readFileSync("./data/jobs.json"));
    const resumeText = "React Node.js developer with 2 years experience";

    const scoredJobs = await Promise.all(
      jobs.map(async job => {
        const result = await matchJob(resumeText, job.description);
        return { ...job, matchScore: result.score, reason: result.reason };
      })
    );

    return scoredJobs;
  });
}
5️⃣ LangGraph – AI Assistant (MANDATORY)
backend/ai/graph.js
import { StateGraph } from "@langchain/langgraph";

const graph = new StateGraph({
  channels: {
    intent: "string",
    filters: "object"
  }
});

graph.addNode("detect_intent", async (state) => {
  if (state.input.includes("remote")) {
    return { intent: "FILTER_REMOTE" };
  }
  return { intent: "SEARCH" };
});

graph.addNode("apply_filter", async () => {
  return { filters: { workMode: "Remote" } };
});

graph.addEdge("detect_intent", "apply_filter");

export const assistantGraph = graph.compile();
backend/routes/assistant.js
import { assistantGraph } from "../ai/graph.js";

export default async function (app) {
  app.post("/", async (req) => {
    const result = await assistantGraph.invoke({
      input: req.body.message
    });

    return result;
  });
}
6️⃣ Frontend (React)
export async function fetchJobs() {
  const res = await fetch("http://localhost:3001/jobs");
  return res.json();
}

export async function sendMessage(message) {
  const res = await fetch("http://localhost:3001/assistant", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ message })
  });
  return res.json();
}
frontend/src/App.jsx
import { useEffect, useState } from "react";
import { fetchJobs } from "./api";

function App() {
  const [jobs, setJobs] = useState([]);

  useEffect(() => {
    fetchJobs().then(setJobs);
  }, []);

  return (
    <div>
      <h1>AI Job Tracker</h1>
      {jobs.map(job => (
        <div key={job.id}>
          <h3>{job.title}</h3>
          <p>Match Score: {job.matchScore}%</p>
        </div>
      ))}
    </div>
  );
}

export default App;
7️⃣ How to Run (Local)
# Backend
cd backend
npm install
npm run dev

# Frontend
cd frontend
npm install
npm run dev
