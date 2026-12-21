# EdTask — An AI workspace for teachers

**Semen Dergachev · Solo developer · Private beta**

Teachers can prepare a lesson, ask a Gemini-powered agent to revise their notes and share selected materials with students. Each teacher can connect a custom domain for student access.

## Editing a lesson

A teacher can ask the agent to simplify a difficult explanation directly in the lesson notes. The agent uses the Gemini API and can make changes inside the workspace. Teachers decide which materials students can see.

## Engineering decisions

- **Private workspaces.** Each teacher has a separate workspace. Students see the content their teacher chooses to share.
- **Real-time collaboration.** The client keeps the active workspace in memory. PostgreSQL stores a history of events so the application can reconstruct state when a session resumes.
- **Shared infrastructure.** Redis coordinates locks, caching and rate limits. MinIO stores private files.
- **Testing.** The project includes Vitest and Playwright tests for collaborative editing, synchronization and access control.

## My role

I designed the architecture, wrote specifications and directed AI coding agents through implementation and review. I personally review critical code and manage deployment. A small group of users is testing the product.

**Stack** · TypeScript, Next.js, PostgreSQL, Prisma, Redis, MinIO, Docker Compose, Gemini API

[Teacher sign-in](https://teach.hare.ge/) · Access is limited to beta participants. The source code is private.
