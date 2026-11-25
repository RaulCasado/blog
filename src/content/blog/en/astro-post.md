---
title: 'Astro and Why I Chose It'
description: 'Exploring why I chose Astro for my blog, its advantages, when it shines, and considerations compared to other frameworks.'
pubDate: '2025-06-04'
heroImage: '../../../assets/blog/blog-placeholder-1.jpg'
heroImageAlt: 'Astro placeholder'
tags: ['astro', 'web_development']
lang: 'en'
---

## Introduction

When I started this blog, I spent a good while looking at frameworks. There were so many options that picking one felt like a project of its own. I ended up with Astro, and I want to tell you why. I'll also tell you when I think it's not worth it, because it isn't all upsides.

I'm not going to decide for you. Every project has its quirks, and what worked for me may not fit you. But if you're in that stage of comparing tools, maybe I can save you a few hours of open tabs.

## What is Astro?

Astro is another web framework, sure. The difference is how it sees a page: as islands. Picture each interactive component as a small island of JavaScript, separate from the rest of the content. The rest is HTML and CSS that arrive at the browser as they are. That way only the islands' JavaScript gets downloaded, not the whole page's.

On a blog you notice. Pages load fast, reading doesn't stall, and interactivity is there when you need it. Astro prioritises sending plain HTML and keeping JavaScript for the parts that really need it. For blogs and static sites, I think it's a very sensible choice.

### Component Syntax Differences

One of the things that drew me in was how clean the code looks. Here's an Astro component next to the same one in React:

**Astro Component:**
```astro
---
// Your JavaScript/TypeScript goes here (script section)
const greetings = "Hello World";
const items = ["Item 1", "Item 2", "Item 3"];
---

<div>
  <h1>{greetings}</h1>
  <ul>
    {items.map(item => <li>{item}</li>)}
  </ul>
</div>

<style>
  /* Your CSS goes here - it's automatically encapsulated */
  h1 {
    color: blue;
  }
</style>
```

**Same Component in React:**
```jsx
import React from 'react';
import './some.css'; // CSS imported separately

function MiComponent() {
  const greetings = "Hello World";
  const items = ["Item 1", "Item 2", "Item 3"];

  return (
    <div>
      <h1>{greetings}</h1>
      <ul>
        {items.map((item, index) => <li key={index}>{item}</li>)}
      </ul>
    </div>
  );
}

export default MiComponente;
```

In Astro, JavaScript, HTML and CSS live in the same file, each in its own block. You read top to bottom instead of jumping from one file to another. And the component's CSS is scoped automatically, so you don't need extra config or a CSS-in-JS library.

### Markdown (MD) vs. MDX: Content Beyond Just Text

In a blog, how you handle content matters almost as much as the framework. Astro supports both Markdown and MDX, and the difference between them takes a minute to grasp.

**Markdown (.md):** it's a lightweight markup language that lets you format plain text in a simple, readable way. It's ideal for text-based content, like most blog articles. It's easy to learn and write, and it generates simple HTML.

```markdown
# My Article Title

This is a paragraph in **bold** and *italics*.

- List item
- Another item
```

**MDX (.mdx):** MDX is Markdown with JSX inside. You can import and use interactive components (from React, Vue, Svelte, etc.) directly in your content, as if they were custom HTML tags. That gives you room to move without building the whole page in another framework.

```jsx
import MyInteractiveComponent from '../components/MyInteractiveComponent.astro';
import AnotherReactComponent from '../components/AnotherReactComponent.jsx';

# My Title with Components

This is a paragraph. Here I can include my Astro component:
<MyInteractiveComponent client:load />

And here I can use a React component within my MDX:
<AnotherReactComponent greeting="Hello from React" />

I continue with my blog content.
```

For a blog like mine, that flexibility is a big deal. I write almost everything in Markdown, but if one day I need an interactive calculator, a chart or an image carousel inside an article, I drop the component right where I want it instead of rebuilding the whole page in React. The rest stays static and only the island loads its JavaScript.

## Server-Side Rendering (SSR) with Astro: A Unique Perspective

Server-Side Rendering (SSR) means generating the HTML on the server and sending it complete to the browser. The user sees the content before JavaScript runs, which helps SEO and the first load.

Next.js, Nuxt.js and SvelteKit offer SSR. Astro does too, but it approaches it differently.

### Traditional SSR in Other Frameworks

In Next.js, for example, the whole page hydrates. Once the HTML has loaded, the client's JavaScript wakes up and takes over the interactive elements. Even if only one button needs interactivity, the JavaScript for the entire page is sent and executed. That can slow down startup and interactivity.

### SSR and Astro's 'Island' Architecture

Astro can render pages on the server too. What's different is what happens next: when the HTML reaches the browser, Astro hydrates only the components you've marked for the client (client:load, client:visible, etc.), and nothing else.

- Non-interactive content (text, static images) is rendered on the server and arrives as plain HTML. It loads instantly and search engines like it.
- Only the islands' JavaScript is sent. If a component isn't interactive, nothing goes to the client.
- There's no global hydration. Astro skips that huge cost, so the page responds almost from the first second.

Astro keeps the good parts of SSR (initial load, SEO) and adds the islands. The result is far less JavaScript on the client and a feeling of speed you notice.

## How does Astro achieve that speed?

The base is "Zero JavaScript by Default": by default it ships no JavaScript, just the code the interactive components need. Then there are a few more pieces:

- **Static HTML generation:** components compile to plain HTML and the browser gets only what it needs to paint the page, without waiting for JavaScript it doesn't use.
- **Island architecture:** only interactive components hydrate, isolated from the rest. The rest of the page loads without waiting.
- **Efficient tree-shaking:** Astro removes dead code and sends only what's used.

### Performance comparison

To give you an idea of the difference, here are some rough numbers from simple blog-like sites:

| Framework | Initial load time | Sent JS size | Compilation time | Lighthouse score |
|-----------|-------------------|--------------|------------------|------------------|
| Astro     | ~0.5s             | ~30KB        | ~1.5s            | 95-100           |
| Next.js   | ~1.2s             | ~90KB        | ~3s              | 85-95            |
| Gatsby    | ~1.0s             | ~120KB       | ~5s              | 80-95            |
| Hugo      | ~0.3s             | ~0-10KB     | ~0.8s            | 95-100           |
| Plain HTML| ~0.4s             | 0KB          | N/A              | 95-100           |

*Note: These numbers are approximate and may vary depending on project complexity, optimisation and hosting. Based on testing of simple blog-like sites with static content and minimal interactivity*.

Astro sits close to plain HTML while giving you the conveniences of a framework. That mix is what sold me.

## Advantages of using Astro

So why did I pick it for this blog? These are the reasons that weighed most:

1. **Performance**: Astro generates static sites that are fast and light. On a blog, loading speed shows up in the experience. Nobody likes waiting for a page to finish loading.

2. **Framework flexibility**: you can use React, Vue, Svelte or none of them, and pick the right tool for each task. Careful, though: if you end up with too many frameworks and most components are React, you might have been better off with React from the start. I've thought about that more than once.

3. **Simplicity**: the setup is short and you don't have to fight the framework to get started. If what you want is to write, that helps. Creating a blog is pretty direct, and you keep more hours for writing and research.

4. **Good SEO**: by generating static HTML, search engines index your content without trouble. If nobody finds you, the blog isn't much use.

5. **Growing community and ecosystem**: Astro is relatively new, but the community is growing and there are examples for almost everything. When I've got stuck, I've found answers fairly easily.

## When should you consider using Astro?

Astro shines when content and speed call the shots. Some examples:

- **Blogs and content sites:** like this very blog.
- **Corporate websites and landing pages:** where the first impression and loading speed matter.
- **Static e-commerce:** with the cart or checkout handled by external services.
- **Portfolios and personal pages:** to show your work quickly and professionally, like mine.
- **Documentation and reference sites:** because content is the point.

My blog falls into two of these categories (blog and portfolio). If yours fits one, Astro is worth a look.

## When should you avoid Astro?

Astro isn't the answer to everything. Some projects are better off elsewhere:

- **Highly interactive applications (complex SPAs):** if your project is a Single Page Application with lots of client-side interactivity, complex state and constant updates, Astro isn't the most efficient choice.
- **Dashboards and administrative tools:** for interfaces with lots of interactive charts, dynamic tables and constant data entry, a more client-centric framework might suit you better.
- **Projects with real-time requirements:** if you need instant updates, like chats or notifications, Astro isn't the best option.

For projects like that, React, Vue or Svelte will probably fit better. Astro can handle some interactivity, but it's built for static sites, not highly dynamic applications. And that's fine: not every technology fits every project.

## My experience with Astro

Building this blog and portfolio with Astro has been pretty smooth. The docs are good and there are plenty of examples, so the learning curve is short. The community answers when you ask, too.

What surprised me most is how easy it is to put content in Markdown. I can focus on writing and forget the technical side. File-based routing felt intuitive as well: create a file in the pages directory and Astro generates the route.

The built-in image optimisation has helped with performance. It cuts the weight without a visible hit to quality.

I haven't added plugins or complex integrations yet. Still, Astro's flexibility gives me room to scale the project if I ever need to. For now, I'm happy with the choice.

## Additional considerations: pnpm and dependency management

Not unique to Astro, but my experience has improved a lot since I started using pnpm for dependencies. What is pnpm, and why does it matter?

pnpm is a Node.js package manager built around a global content-addressable store. npm and yarn install a full copy of each dependency in every node_modules; pnpm keeps one copy and creates symlinks from each project. That means two things:

- **Space savings:** if several projects use the same version of a dependency, it's downloaded once. It can save you gigabytes of disk.
- **Faster installs:** you don't repeat the same download over and over, and you notice it on projects with lots of dependencies.

Astro doesn't force you to use pnpm, but the combination works well. For me it's been the perfect complement to keep the environment light, in line with Astro's philosophy.

## Conclusion

I chose Astro for the performance, the flexibility to mix frameworks and because it lets me focus on content. The islands and SSR give it a way of working that fits a blog, and MDX covers me if I ever want something interactive.

If you're thinking about using it, try a small project first. Every project is different, and what works for me may not fit you. Research, compare and pick what lets you sleep at night.

What about you? Have you used Astro, or are you planning to? Tell me in the comments, I like reading other people's experiences.

## Additional resources

- [Official Astro Documentation](https://astro.build/docs)
- [Astro Example Projects Built with Astro](https://astro.build/examples)
- [pnpm Official Website](https://pnpm.io/)
- [MDX Documentation](https://mdxjs.com/)
- [i18n Astro](https://docs.astro.build/en/recipes/i18n/)
