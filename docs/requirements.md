# Requirements: React Learning App

## 1. Purpose
An interactive React application in which beginner web developers learn, step by step, all the essential terms and concepts needed to understand React and build React applications.

## 2. Target audience
Beginner web developers who know other programming languages (for example Python) but have no experience with JavaScript or React.

## 3. Teaching mode
- **Step-by-step** guidance, one concept at a time. Code is **not** generated in full up front.
- For each concept: explanation, a small example, application, and a check of understanding.
- **Mixed mode**: sometimes the learner writes the code, sometimes the agent does.
- When the agent writes code, it explains **why** it was written that way and **refers to Python** (analogies or differences).
- For code written by the learner, the agent reviews it and explains any corrections.

## 4. Content (suggested order)
1. Modern JavaScript recap: `const`/`let`, arrow functions, destructuring, spread/rest, modules, array methods, promises and async/await.
2. JSX and components.
3. Props.
4. State and events.
5. Conditional rendering, lists and `key`.
6. Forms.
7. Effects (`useEffect`).
8. Hooks (built-in and custom).
9. Context.
10. Routing.
11. Further topics as the course grows.

Exercises are independent, with **no single application theme**.

## 5. Technical stack
- **Next.js + TypeScript** (strict mode), **no Vite**.
- Next.js-specific concepts (server components, folder-based routing) are deferred until a lesson introduces them explicitly.

## 6. Agent instruction files
- `AGENTS.md`: the main file; **all** conventions are written only here.
- `CLAUDE.md` and `.github/copilot-instructions.md`: contain only a reference to `AGENTS.md`, without copying its content.

## 7. Language
- All documentation is in English: `docs/requirements.md`, `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `README.md`.

## 8. Out of scope (for now)
- Running `create-next-app`, installing dependencies, and writing lessons and exercises. These are the next steps, after the documentation is approved.

## 9. Success criteria
- A learner coming from Python can explain and apply every concept in the list.
- Each concept has at least one exercise completed together with the agent.
- Conventions exist in a single place (`AGENTS.md`), with no duplication.

## 10. Open questions
- Exact folder structure for exercises.
- Testing framework (if needed).
- Level of detail for Next.js concepts at a later stage.
