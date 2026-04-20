# SimAPI

**Build frontend against reality, not assumptions.**

SimAPI is a local-first backend simulator that lets developers build against real API behaviour — routing, auth, validation, latency, and failure — before the backend exists.

---

## 🚫 The problem

Frontend development often depends on a backend that doesn’t exist yet.

Common workarounds:

* Hardcoded JSON responses → fast, but unrealistic
* Postman mock servers → tedious and disconnected
* Framework-specific mocks → not reusable across stacks

All of them break down when you need:

* real auth flows
* validation errors
* loading states
* failure scenarios

---

## ✅ The approach

SimAPI gives you a **real HTTP server** that behaves like a backend — without building one.

* Define endpoints in **TypeScript**
* Simulate **auth, validation, and errors**
* Add **latency and flaky responses**
* Run locally or deploy anywhere Node runs
* Point any frontend (web, mobile, backend) to it

---

## ⚡ Quick example

```ts
import { AppResponse } from "simapi";

export const getPosts = {
  path: "/api/posts",
  method: "GET",
  type: "open",
  handler: () => {
    AppResponse.delay(800);
    AppResponse.fail(0.2);

    return AppResponse.success({
      data: AppResponse.fake.array(10, {
        id: AppResponse.fake.number(),
        title: AppResponse.fake.string(),
      }),
    });
  },
};
```

---

## 🧠 Why SimAPI

Because **hardcoded JSON lies to your frontend**.

SimAPI lets you:

* Build real loading states
* Handle real error flows
* Test retries and edge cases
* Develop independently of backend progress

---

## 🧩 What it is (and isn’t)

**SimAPI is:**

* a local-first API simulator
* framework-agnostic
* code-first and version-controlled

**SimAPI is not:**

* a GUI mock builder
* tied to any frontend framework
* a production backend framework

---

## 🚀 Getting started

```bash
npx simapi init my-server
cd my-server
npm install
npm run serve
```

Your mock backend is now running at:

```
http://localhost:3000
```

---

## 📦 Packages

* `simapi` — core engine + CLI
* `@simapi/console` — optional debugging UI

---

## 🛠 Philosophy

* **Local-first** — no accounts, no cloud dependency
* **Code-first** — real logic, not static config
* **Real behaviour > fake responses**
* **Fast iteration over perfect modelling**

---

## 📍 Status

Early stage. Actively being built and refined.

Expect rapid iteration and breaking changes.

---

## 🤝 Contributing

Contributions, feedback, and ideas are welcome.

Open an issue or start a discussion.

---

## 📄 License

MIT
