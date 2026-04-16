## Welcome to Pennylane 👋

We're a fintech startup building the financial OS for SMEs and startups.

We allow business owners to make better decisions and accountants to focus on advising their clients.

Today, we serve over 1 million SMEs in France and over 6000 accounting firms that provides them bookkeeping
services.

From a more technical standpoint, we do have:
- 250k weekly active SME users
- 45k weekly active accountants

During a typical workday, we do handle:
- about 10k HTTP requests / second
- about 1k background jobs / second
- about 130k queries / second to our Postgresql cluster

Here's what out tech environment looks like:
- ~350 developers working fully remotely from Europe and the Middle-east
- ~200 commits every day through Pull Requests
- 30 deployments a day, fully automated through CI / CD
- a monolith Rails / React (TypeScript) main application, and 36 other repos for tooling / data pipelines
- test coverage : ~95% of the Rails back-end, ~90% of the Typesript front-end

You can read more about our Engineering Culture [on Medium](https://medium.com/pennylane-engineering/our-engineering-principles-ab0613a0574d)

Things we love ❤️:
- taking care of our Postgres DB: hunting down the N+1, looking into index performance, writing complex but efficient scopes for business-logic
- linters and automated tools: we add checks for our internal coding standards with eslint and rubocop extensions to ensure code quality

We're hiring for lots of Tech & Product roles, you can find the openings on [our website](https://www.pennylane.com/careers)
