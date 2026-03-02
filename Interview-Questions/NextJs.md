
# 1. What is Static Site Generation (SSG)?
>>`(SSG) is a method of generating HTML pages at build time, for fast load and SEO-friendly pages.`
[ The page is built once during build, ready to serve to all users.

# 2. What is Server-Side Rendering (SSR)?
>>`The server renders the page and sends full HTML to the browser, improving initial load time and SEO.`
[The server builds the page for every request.

# 3. What is the Client-Side Rendering (CSR)?
>>`When the browser (client) renders the page using JavaScript, instead of the server sending fully built HTML.`

# 4. Difference between Server-Side Rendering (SSR) and Static Site Generation (SSG) in Next.js?
>>`SSR generates pages on each request, while SSG generates pages at build time. SSR is better for dynamic content, while SSG is better for static content.`

# 5. Explain the concept of Incremental Static Regeneration (ISR) in Next.js.
>>`ISR allows you to update static pages after the site has been built and deployed. You can specify a revalidation time, and Next.js will regenerate the page in the background when a request comes in after the specified time.`

# 6. How SEO can be improved in Next.js applications?
[ Use Pre-rendering (SSR or SSG)
[ Use Head component to manage meta tags and title
[ Use semantic HTML (Use proper tags: <h1>, <h2>, <p>, <article>, <section>)
[ Use<Image> and <Link> for optimized images and links
[ XML Sitemap `A sitemap is an XML file that lists all the pages on your website. It tells search engines like Google what pages exist and helps them crawl your site efficiently.`
[ Robots.txt `A robots.txt file tells search engine crawlers which pages to crawl or avoid.`
[ structured data `Structured data provides information about the page and classifies the page content. It helps search engines understand the content better.`
```js
<Head>
  <script
    type="application/ld+json"
    dangerouslySetInnerHTML={{
      __html: JSON.stringify({
        "@context": "https://schema.org",
        "@type": "Organization",
        "name": "My Website",
        "url": "https://example.com",
        "logo": "https://example.com/logo.png"
      })
    }}
  />
</Head>
```

# 7. What is HMR (Hot Module Replacement) in Next.js?
>>`HMR is a feature that allows modules to be updated in the browser without a full page reload. This speeds up development by preserving application state while making changes.`

# 8. Difference between Layouts and Templates in Next.js?
>>`A Layout is a wrapper component that’s shared across multiple pages.(Navbar, Sidebar, Footer)`
>>`A Template looks similar to a Layout but it re-renders on every navigation.`

# 9. What is getStaticPaths in Next.js?
>>`getStaticPaths is used with dynamic routes to tell Next.js which pages to pre-build at build time — helping improve speed and SEO for dynamic sites like blogs, products, etc.`

# 10. What do you understand by code splitting in Next.js?
>>`Code Splitting means dividing your JavaScript bundle into smaller chunks so the browser only downloads what it needs for the current page, instead of the entire app at once.`
`Next.js automatically splits code by page. That means each page and its dependencies are served only when visited.`
`Next.js, code splitting happens automatically at the page level. Each page only loads the JavaScript it needs, improving performance and load times.`

# 11. How do you handle data fetching in Next.js?
>>`Next.js provides several methods for data fetching:`
`getStaticProps`: Fetch data at build time for static generation.
`getServerSideProps`: Fetch data on each request for server-side rendering.
`getStaticPaths ` : Define dynamic routes to pre-render pages based on data. (for example, /blog/[id].)
`Client-Side Fetching`: Use React hooks like useEffect to fetch data on the client (fetch, SWR, or React Query)

`In Next.js 13+ (App Router), when you fetch data directly inside a server component, it automatically behaves like getStaticProps or getServerSideProps depending on the fetch configuration — so you don’t need to declare them separately.`

# 12. What is _app.js in Next.js?
>> `_app.js is the top-level component that wraps every page, allowing you to keep shared layout, styles, or logic in one place.`

# 13. What is Prefetching in Next.js?
>>`Prefetching means loading page resources (HTML, JavaScript, etc.) in the background before the user actually clicks a link. `
`So, when the user finally clicks, the new page loads instantly, giving a faster and smoother experience.`
`Next.js automatically prefetches the pages in the background. (/about, /contact and all /*)`

# 14. What is Internationalization (i18n) in Next.js?
>>`the process of making your app support multiple languages and regions — so users can see content in their preferred language automatically.`
```js
// next.config.js
module.exports = {
  i18n: {
    locales: ['en', 'hi', 'fr'],   // supported languages
    defaultLocale: 'en',           // default language
  },
};
```

# 15. What is Serverless Architecture in Next.js?
>> `Serverless architecture allows you to build and run applications without managing servers.`
`means you focus on writing code, and the cloud provider handles scaling, infrastructure, and server management.`

# 16. How do you optimize the performance of a Next.js application?
>> `There are several ways to optimize performance in a Next.js application:`
`1. Use Static Generation (SSG) and Server-Side Rendering (SSR) appropriately to reduce load times.`
`2. Lazy Loading Images and Components.`
`3. Code Splitting and Dynamic Imports to reduce initial load size.`
`4. Caching and CDN`: Use CDN caching for static assets to deliver content faster globally.
`5. Monitor performance using tools like Lighthouse and Vercel Analytics.`

# 17. Difference between Redirects and Rewrites in Next.js?
>>`Redirects send the user to a different URL and update the browser’s address bar accordingly.`
>>`Rewrites change the URL path without changing what the user sees in the browser`
(In Rewrites, When a user visits /about, the browser still shows /about, but Next.js internally renders content from /info. This is useful for clean URLs or proxying API requests.)

```js
 //Rewrites Example
module.exports = {
  async rewrites() {
    return [
      {
        source: '/about',
        destination: '/info',
         //In Redirect just we add here permanent: true/false
      },
    ];
  },
};
```
# 18. How can you achieve dynamic route-based code splitting
>>`We use next/dynamic to dynamically import components based on the routes.`

# 19. What is Dependency Injection?
>>`Dependency Injection (DI) is a design pattern where an object or function gets the things (dependencies) from an external source, rather than creating them itself.`

# 20. Difference between Authentication and Authorization?
>> `Authentication is the process of verifying who a user is. When a user logs in using an email and password, the system verifies the credentials. If they are valid, the user is authenticated.`
>> `Authorization, is the process of determining what an authenticated user is allowed to do. For example, after logging in, a user may have access to certain pages or features based on their role (like admin or regular user).`

# 21. What is Middleware ?
>> `Middleware is function that run during the request-response cycle in a web application. They can modify the request or response objects, perform actions like logging, authentication, or data parsing before passing control to the next function in the stack.`

>> `Middleware is code that can process or modify the request before it reaches the controller and can also process or modify the response before it is sent back to the client.`
[Example : `When the client sends a request to /dashboard, it first passes through an authentication middleware which checks request header and validates the JWT token, and decides whether the request should continue.`
