# CareerQuest: AI-Driven Career & Education Ecosystem

CareerQuest is a high-performance, AI-powered platform engineered to navigate the complex decision-making matrix of modern education and career planning. It serves as a centralized intelligence hub for students, providing personalized, data-driven insights through advanced Generative AI and interactive data visualizations.

---

## 🎯 Project Motive & Vision

The primary motive behind **CareerQuest** is to solve the "Paradox of Choice" in career planning. Students often face an overwhelming volume of information with insufficient context. CareerQuest bridges this gap by:

1.  **Personalizing Guidance:** Utilizing Large Language Models (LLMs) to transform static assessment data into dynamic, actionable career strategies.
2.  **Visualizing Pathways:** Abstracting complex educational hierarchies into intuitive, interactive roadmaps and timelines.
3.  **Empowering Stakeholders:** Providing parents with high-level analytical dashboards to monitor and support their child's developmental trajectory.
4.  **Reducing Friction:** Consolidating disparate resources—from alumni success stories to academic study hubs—into a single, unified interface.

---

## 🛠 Technical Implementation

The application is built on a modern, scalable architecture designed for high performance, accessibility, and AI integration.

### Core Technology Stack
-   **Framework:** [Next.js 15+](https://nextjs.org/) (App Router Architecture) for optimized server-side rendering and client-side transitions.
-   **AI Orchestration:** [Firebase Genkit](https://firebase.google.com/docs/genkit) for structured, type-safe interactions with the Gemini 2.5 Flash model.
-   **State Management:** React Hooks and Context API for localized UI state and data flow.
-   **UI/UX Framework:** [Tailwind CSS](https://tailwindcss.com/) with [ShadCN UI](https://ui.shadcn.com/) (Radix UI primitives) for a consistent, accessible design system.
-   **Data Visualization:** [Recharts](https://recharts.org/) for rendering complex aptitude and performance metrics.
-   **Typing:** [TypeScript](https://www.typescriptlang.org/) for robust static analysis and developer productivity.

### AI Integration Strategy
CareerQuest leverages **Genkit Flows** to encapsulate complex prompt engineering and model interactions:
-   **Consultant Chatbot:** Implements a conversational interface for ad-hoc career queries.
-   **Suggestion Engine:** Analyzes multi-dimensional user inputs (test results, interests, strengths) to synthesize bespoke educational paths.
-   **Content Generation:** Dynamically generates descriptive context for career nodes within the roadmap explorer.

---

## 🚀 Detailed Project Tour

This section provides a technical walkthrough of the application's core modules.

### 1. Intelligence Center (AI Features)
-   **AI Consultant (`/src/app/ai-consultant`):** A sophisticated chat interface. The logic resides in `src/ai/flows/ai-consultant-chatbot.ts`, utilizing Genkit's `defineFlow` to manage session-based interactions.
-   **Career Suggestions (`/src/app/career-suggestion`):** A specialized form that pipes data to the `aiCareerSuggestion` flow. It performs thematic analysis to recommend careers and educational specializations.

### 2. Assessment & Discovery
-   **Psychometric Career Test (`/src/app/career-test`):** A 20-question multi-category assessment (Interests, Personality, Situational, Aptitude).
    -   *Logic:* `src/app/career-test/page.tsx` manages question state and calculates a dominant profile (Analyst, Creative, Helper, Organizer).
    -   *Results:* Dynamic routing at `src/app/career-test/results/[profile]/page.tsx` renders a detailed analysis using data from `src/lib/career-test-results-data.ts`.

### 3. Visualization Engines
-   **Interactive Roadmaps (`/src/app/roadmaps`):** Visualizes educational branching logic. It supports both Flowchart and conceptual Board Game modes. Data is normalized in `src/lib/roadmap-data.ts`.
-   **Longitudinal Timeline (`/src/app/timeline-tracker`):** Tracks academic milestones. Includes detailed mock metadata for university applications (seats, fees, courses).
-   **Comparative Arena (`/src/app/career-arena`):** A side-by-side benchmarking tool for evaluating careers based on Salary, Growth, Work-Life Balance, and Stability.

### 4. Resource & Stakeholder Portals
-   **Parent Dashboard (`/src/app/parent-dashboard`):** Provides a high-level view of aptitude scores using the `AptitudeChart` component (`src/components/parent-dashboard/aptitude-chart.tsx`).
-   **Study Hub (`/src/app/study-hub`):** A minimalist library interface using categorized icons and bubbles to represent academic resources.
-   **Alumni Network (`/src/app/alumni`):** A professional showcase of success stories with interactive hover states.

---

## 📁 Repository Structure

```text
src/
├── ai/                # Genkit configuration and AI Flows
├── app/               # Next.js App Router (Pages & Layouts)
├── components/        # Shared UI components (ShadCN, Layout, Icons)
├── hooks/             # Custom React hooks (e.g., use-toast, use-mobile)
├── lib/               # Utility functions, constants, and mock datasets
└── firebase/          # Firebase client initialization and utilities
```

---

## 🔧 Future Scalability
-   **Authentication:** Integration with Firebase Auth for persistent user profiles.
-   **Database:** Migrating mock data to Cloud Firestore for real-time career tracking.
-   **RAG Integration:** Connecting Genkit to a vector database for hyper-accurate college admission data.
-   **Analytics:** Advanced reporting for institutional users (schools and career centers).

---
*Built with precision for the next generation of professionals.*