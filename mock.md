Data for testing is mocked by [Mock Service Worker](https://github.com/mswjs/msw) under **mocks** directory

To enable the worker to mock data, uncomment 
```typescript
if (process.env.NODE_ENV === "development") {
  const { worker } = require("./mocks/browser");
  worker.start();
}
```
in [index.tsx](https://github.com/CodeMagician0/online-library-frontend/blob/main/src/index.tsx) file