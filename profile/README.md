# SimAPI is retired: use mockpit

SimAPI is no longer maintained, and its code is no longer public.

It set out to give frontend and mobile developers a backend that behaves like the real one (routing, auth, validation, latency and failures) before the real one exists. It grew too complex for that job: a TypeScript project to scaffold, a Node runtime, and handlers to write for every endpoint.

**[mockpit](https://github.com/MayR-Labs/mockpit-go)** does the same job more simply, and replaces it.

- **One file.** Routes, responses, fake data, auth, validation, errors and seeded CRUD collections live in `mockpit.yaml` or `mockpit.json`, committed with your app, so the whole team runs the same mock API.
- **One binary.** No Node, no `npm install`: download it and run `mockpit run`.
- **A console in the browser** edits the file for you and shows every request that came in.
- Latency, flaky responses, rate limits and chaos, templates with fake data, request recording, and OpenAPI import.

```bash
mockpit init   # write a starter mockpit.yaml
mockpit run    # mock API at localhost:4010, console at /__console
```

Install it and read the docs at **[github.com/MayR-Labs/mockpit-go](https://github.com/MayR-Labs/mockpit-go)**.

---

Made by [MLabs](https://opensource.mlabs.ng).
