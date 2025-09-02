# 🧪 Testing & Debugging with Next.js

This is a learning/test project using **Next.js**, **Vitest**, **Playwright**, and **Testing Library** to explore modern frontend testing and debugging techniques.

---

## 🔧 Tech Stack

- **Next.js** `14.2.32`
- **React** `18`
- **Vitest** – Unit testing
- **Playwright** – End-to-end testing
- **@testing-library/react** – DOM testing utilities
- **Tailwind CSS** – Utility-first styling
- **VSCode Debugger Config** – Full-stack debugging for Next.js

---

## 📦 Installation

1. **Clone the repo**

```bash
git clone https://github.com/LaZyFee/Testing_-_Debugging_vitest_playwright.git
cd your-repo-name
```

2. **Install dependencies**

```bash
npm install
```

---

## 🏃‍♂️ Available Scripts

| Script          | Description                          |
| --------------- | ------------------------------------ |
| `npm run dev`   | Start the Next.js development server |
| `npm run build` | Create a production build            |
| `npm run start` | Start the production server          |
| `npm run lint`  | Run ESLint checks                    |
| `npm run test`  | Run unit tests with Vitest           |
| `npm run e2e`   | Run E2E tests with Playwright        |

---

## 🧪 Testing

### ✅ Unit Testing with Vitest

**File example: page.test.tsx**

```typescript
import { expect, test } from "vitest";
import { render, screen } from "@testing-library/react";
import Page from "./page";

test("Page", () => {
  render(<Page />);
  expect(screen.getByRole("heading", { level: 1, name: "Home" })).toBeDefined();
});
```

### 🧭 E2E Testing with Playwright

Run all E2E tests:

```bash
npm run e2e
```

**Example: e2e.spec.ts**

```typescript
import { test, expect } from "@playwright/test";

test("has title", async ({ page }) => {
  await page.goto("http://localhost:3000");
  await expect(page).toHaveTitle(/Next.js Test Bed/);
});
```

---

## 🐞 Debugging with VSCode

This project includes preconfigured VSCode launch configurations for debugging Next.js both client-side and server-side.

### .vscode/launch.json

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Next.js: debug server-side",
      "type": "node-terminal",
      "request": "launch",
      "command": "npm run dev"
    },
    {
      "name": "Next.js: debug client-side",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:3000"
    },
    {
      "name": "Next.js: debug full stack",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/node_modules/next/dist/bin/next",
      "runtimeArgs": ["--inspect"],
      "skipFiles": ["/**"],
      "serverReadyAction": {
        "action": "debugWithEdge",
        "killOnServerStop": true,
        "pattern": "- Local:.+(https?://.+)",
        "uriFormat": "%s",
        "webRoot": "${workspaceFolder}"
      }
    }
  ]
}
```

> **Note:** Requires the Debugger for Chrome or Edge extension installed in VSCode.

---

## 📚 Learning Goals

- Learn modern testing using **Vitest** and **Playwright**
- Understand **full-stack debugging** in Next.js
- Practice with **dynamic routes**, **React components**, and **testable UI**

---

> Feel free to fork, explore, and extend.

---
