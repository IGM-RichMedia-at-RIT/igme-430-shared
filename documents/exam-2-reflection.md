# Exam 2 Reflection: Build It a Different Way

The Exam 1 reflection asked you to look back at how you prepared. This one looks forward.

All semester you've worked in one stack: Node and Express on the server, MongoDB through Mongoose
for data, Redis for sessions, Handlebars and React for the pages, webpack to bundle the client, and
Heroku to host it. Real teams ship apps on exactly that stack. It's still one choice out of many,
and plenty of developers would build your Project 2 with different pieces.

Question 13 on the exam asked you to pick tools for a job. This is the longer version of that.
Pick one piece of your Project 2 stack, read up on an alternative, and think through what would
change if you had built your project with it. Comparing two tools that do the same job is one of the
best ways to figure out what each part of a web app is actually responsible for.

## What to turn in

- **Handwritten, on paper.** Typed only if you have a DSO accommodation for written assignments.
- **About one page**, roughly 3 to 4 paragraphs answering the questions below, in complete sentences.
- **Your name** on the paper.
- **Due in person at the start of class on Monday, December 7.** No email or myCourses submissions
  unless you've made arrangements with me ahead of time.
- **Credit:** up to 2 points back on Exam 2, which is out of 35. That's almost 6% of the exam,
  enough to move your exam grade by more than half a letter. How much you get is at my discretion
  and depends on how specific and thoughtful your reflection is.

You don't need to install or build anything. Reading the official documentation or the
getting-started tutorial for your pick is enough. Spend enough time with it that you could explain
to a classmate how it does its job.

## Step 1: Pick one swap

| Piece of your Project 2 | What you used | Some alternatives to look at |
|---|---|---|
| Front end | React | Svelte, Vue, Solid |
| Bundling | webpack + Babel | Vite, esbuild, Parcel |
| Server framework | Express | Fastify, Hono, Laravel (PHP), Django (Python) |
| Database | MongoDB + Mongoose | PostgreSQL or SQLite, with a library like Prisma or Drizzle |
| Sessions | Redis | JSON Web Tokens (JWT), or sessions stored in your main database |
| Page templates | Handlebars | EJS, Pug |
| Hosting | Heroku | Render, Railway, Fly.io, Vercel |
| Several pieces at once | | Next.js, SvelteKit, Supabase, Firebase |

The last row is a bigger swing. Next.js and SvelteKit run your front end and your server in one
framework. Supabase and Firebase can replace much of your server and database with a hosted
service. If you pick one of these, be clear about which of your pieces it replaces.

You can pick something that isn't on the list. Just make sure it does the same job as the piece
you're replacing.

## Step 2: Write about it

1. **What job does this piece do in your Project 2?** Point to something specific in your own
   project, like a component, a route, a model, or a config file. Explain what that piece is
   responsible for, not just what it's called.
2. **How would the alternative do the same job?** Take the specific thing you named and describe
   how it would change. What would you write differently, set up differently, or not need at all?
   A short sketch of code or pseudocode is welcome but not required.
3. **What would you gain, and what would you give up?** Think about how much code it takes, how
   hard it is to learn, how it fits with the rest of your stack, and how you'd host it. If you
   swapped your database, what happens to your Mongoose models? If you swapped React, what happens
   to your components?
4. **Would you switch?** Answer for Project 2, and for some other kind of project. Either answer
   is fine as long as you explain why.

If a question on Exam 2 tripped you up and your swap connects to it (the webpack question and
Vite, for example), feel free to bring that in.

## What earns full credit

- It talks about specific parts of *your* project, not a general comparison you could find in a
  blog post.
- It explains what each tool is responsible for, not just its name.
- It's honest about the trade-offs in both directions.
