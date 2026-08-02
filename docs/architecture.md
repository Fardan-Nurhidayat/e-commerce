# Architecture Guardrails

## Guideline must be followed by all teams when developing code

- Consider is the page must be render in SSR (Server Side Rendering) or CSR (Client Side Rendering) and choose the right approach accordingly. If SSR is chosen, ensure that the page is optimized for SEO and performance. If CSR is chosen, ensure that the page is interactive and responsive.
- Always combine a loading indikator with react suspense when fetching data from the server. This will improve the user experience by providing feedback while the data is being loaded.
- When using React Suspense, ensure that the fallback UI is meaningful and provides context to the user about what is happening. Avoid using generic loading spinners without any context.
- Always use error boundaries to catch and handle errors in React components. This will prevent the entire application from crashing and provide a better user experience.
- Using a skeleton loader if the data render in spesific component (like cards , table and etc) is taking time to load. This will provide a visual indication to the user that the content is being loaded and improve the perceived performance of the application.
