# Qucoon Backend Intern Training Plan
**Stack:** Kotlin · Spring Boot · PostgreSQL  
**Duration:** 12 weeks (of a 1-year NYSC posting)  
**Expectation:** Meaningful contribution by Week 10. No extensions.

---

## Overview

This plan takes you from Kotlin fundamentals to writing real backend code on a production stack. The timeline is strict — you are not here to finish courses, you are here to become useful. Courses are a tool, not the destination.

Every week has a deliverable. No deliverable = no progress.

---

## Phase 1 — Kotlin Fundamentals (Weeks 1–3)

**Course:** [Kotlin for Beginners: Learn Programming With Kotlin — Peter Sommerhoff](https://qucoonltd.udemy.com/course/kotlin-course/)

### What to cover

| Week | Sections | Focus |
|------|----------|-------|
| 1 | Variables, basic types, conditionals, loops | Writing and running your first Kotlin programs |
| 2 | Functions, classes, constructors, data classes | Object-Oriented Programming basics |
| 3 | Inheritance, interfaces, nullability, collections, lambdas | Idiomatic Kotlin |

### Rules
- Code along with every lecture. Do not just watch.
- Use **IntelliJ IDEA** from day one. Get comfortable with the IDE early.
- Push all practice code to your training repo on GitHub (see repo setup below).

### Week 3 Deliverable — CLI Project 1: Interactive Quiz
A console application that:
- Asks the user 5 questions
- Accepts text input and tracks score
- Prints a final result at the end

This will be assigned in full detail when you reach Week 3. It must be committed and pushed to your repo before Week 4 begins.

---

## Phase 2 — OOP Consolidation via CLI Projects (Weeks 4–5)

No new course in this phase. You are reinforcing what you learned by building.

### Week 4 Deliverable — CLI Project 2: In-Memory Employee Directory
A program where you can:
- Add an employee (Name, ID, Department)
- List all employees
- Search for an employee by ID

Data disappears when the program closes. Focus: `data class`, `MutableList`, filtering, basic OOP structure.

### Week 5 Deliverable — CLI Project 3: File-Backed Task Manager
Extend the directory concept so data **persists** between runs:
- Write data to a `.csv` file on exit
- Read data back on startup
- Separate your file I/O logic from your menu/UI logic into different classes

Focus: exception handling (`try/catch`), file I/O, single responsibility.

> **Gate:** You do not move to Phase 3 until all three CLI projects are complete, committed, and reviewed. These are not optional.

---

## Phase 3 — Spring Boot with Kotlin (Weeks 6–10)

**Course:** [Build RESTful APIs using Kotlin and Spring Boot — Pragmatic Code School](https://qucoonltd.udemy.com/course/build-restful-apis-using-kotlin-and-spring-boot/learn/lecture/30099982#overview)

This course assumes OOP confidence, which you will have built in Phases 1 and 2.

### What to cover

| Week | Sections | Focus |
|------|----------|-------|
| 6 | Sections 1–9 (Kotlin recap + scope functions) | Quick revision, fill any gaps |
| 7 | Sections 10–13 (Spring Boot setup, first endpoint, JUnit5) | Controllers, dependency injection, basic testing |
| 8 | Sections 14–16 (Bean validation, ControllerAdvice, RequestParam) | Production-quality error handling |
| 9 | Sections 17–19 (JPA relationships, PostgreSQL, TestContainers) | Real database integration |
| 10 | Section 20 + review | Java/Kotlin interop, consolidation |

### Week 10 Deliverable — Mini REST API
Build a small standalone REST API (topic TBD, will be domain-relevant to Qucoon). Must include:
- At least 2 entities with a relationship
- Full CRUD endpoints
- PostgreSQL integration
- At least one integration test

This is your portfolio piece and your proof of readiness.

---

## Phase 4 — First Real Ticket (Weeks 11–12)

You will be assigned a real, scoped ticket on the Qucoon codebase. Small surface area, low blast radius — but real production code.

This is the point of everything above. Reading existing code, understanding the architecture, and making a change that gets reviewed and merged.

---

## Getting Started

Your mentor will provide you with access to a GitHub repository already set up with this structure:

```
qucoon-intern-training/
├── src/
│   ├── phase1/
│   ├── phase2/
│   │   └── cli-projects/
│   └── phase3/
└── README.md
```

**Step 1 — Clone the repo**
```bash
git clone https://github.com/YOUR_ORG/qucoon-intern-training.git
cd qucoon-intern-training
```

**Step 2 — Open in IntelliJ IDEA**

File → Open → select the cloned folder.

**Step 3 — Verify Git is working**
```bash
git status
```

You should see `On branch main, nothing to commit`. If you see errors, flag it before proceeding.

### Commit discipline
- Commit after every meaningful session. Not after every line.
- Commit message format: `phase1: add quiz app`, `phase2: complete employee directory`
- Never push broken code to `main`. Create a branch if you're mid-feature.

---

## General Expectations

- **Daily minimum:** 2 focused hours of study/coding. Watching without coding does not count.
- **Blockers:** If you are stuck for more than 30 minutes, flag it. Do not sit on blockers.
- **Questions:** Come with what you tried, not just what broke.
- **Deadlines:** The timelines above are not suggestions. Falling a full week behind without communication is a red flag.

The goal is not to finish the courses. The goal is to write code that works in a production environment. Keep that in mind every day.
