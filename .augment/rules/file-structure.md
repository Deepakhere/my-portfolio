# 📁 Folder Structure Rules for Components, Pages & API Services

This document defines the standard folder structure for all **components**, **pages**, and **API service logic** in the project.

The goal is to keep the architecture:

- Scalable
- Clean
- Easy to maintain
- Separation of UI, logic, and API layers

---

# 1️⃣ Component & Page Folder Structure

Every component or page must have its own folder:

---

## 🧠 File Responsibilities

### 1️⃣ `ComponentName-controller.ts`

**Contains:**

- Business logic
- Event handlers
- Reusable functions
- API calls
- Form validation logic
- State management (if not using global store)

---

### 2️⃣ `ComponentName-view.tsx`

**Contains:**

- JSX / TSX markup
- Rendering logic
- Props receiving
- UI structure
- Component composition

**Does NOT contain:**

- Business logic
- Heavy logic or API calls
- Reusable utility functions

---

### 3️⃣ `index.ts`

**Purpose:**  
Central export file to simplify imports.

**Example:**

```ts
export { default } from "./ComponentName-view";

Login/
│── Login-controller.ts
│── Login-view.tsx
│── index.ts
signup/
│── signup-controller.ts
│── signup-view.tsx
│── index.ts

and for service folder structure

services/
│── login/
│   │── useLogin.ts        # React hook for login API call
│   │── index.ts           # Export hook
│
│── signup/
│   │── useSignup.ts       # React hook for signup API call
│   │── index.ts           # Export hook
│
│── forgotPassword/
│   │── useForgotPassword.ts
│   │── index.ts
```
