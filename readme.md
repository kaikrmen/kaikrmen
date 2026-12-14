# Carmen Cecilia León

Senior software engineer in Maracaibo, Venezuela. I work remotely with teams in the US, Europe and Latin America.

I build full-stack products and the AI systems inside them: MCP servers, RAG, agents, and the backend that keeps them honest. 6 years with TypeScript, React, Node.js, Python and AWS, the last 3 also with LLMs.

[LinkedIn](https://www.linkedin.com/in/krmenkashi) · Open to remote roles

## Live projects

Each one runs in public, has its design decisions written down, and lists what it does not do.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://tenantboard.vercel.app"><img src="img/tenantboard.png" alt="A project board with four columns of cards"></a>
      <h3><a href="https://github.com/kaikrmen/tenantboard">tenantboard</a></h3>
      <p>A project board that people and AI assistants share under the same rules. PostgreSQL separates the tenants, and the UI, the API and the MCP server use one service layer.</p>
      <p>TypeScript · React · Fastify · PostgreSQL · MCP<br><a href="https://tenantboard.vercel.app">Open the demo</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://hookrelay-go.vercel.app"><img src="img/hookrelay.png" alt="A board with one lamp for each webhook delivery attempt"></a>
      <h3><a href="https://github.com/kaikrmen/hookrelay">hookrelay</a></h3>
      <p>A webhook relay with signed events, retries, dead letters and replay. It refuses to connect to internal addresses, even if DNS changes after the check.</p>
      <p>Go · PostgreSQL<br><a href="https://hookrelay-go.vercel.app">Open the demo</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://grounded-docs-demo.vercel.app"><img src="img/grounded-docs.png" alt="A page to ask questions about a handbook"></a>
      <h3><a href="https://github.com/kaikrmen/grounded-docs">grounded-docs</a></h3>
      <p>Answers questions about documents, quotes the passage, and says when the answer is not there. The README reports where it fails.</p>
      <p>Python · FastAPI · hybrid search · evaluation in CI<br><a href="https://grounded-docs-demo.vercel.app">Open the demo</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://ledger-service-kl.vercel.app"><img src="img/ledger-service.png" alt="Accounts and entries that add up to zero"></a>
      <h3><a href="https://github.com/kaikrmen/ledger-service">ledger-service</a></h3>
      <p>A double-entry ledger. The same request is carried out once, and 40 withdrawals at the same moment cannot overdraw an account.</p>
      <p>Java · Spring Boot · PostgreSQL<br><a href="https://ledger-service-kl.vercel.app">Open the demo</a></p>
    </td>
  </tr>
</table>

Also here: [portfolio-optimizer](https://github.com/kaikrmen/portfolio-optimizer), a Python API that builds an investment portfolio under a risk limit, and [DreamForge](https://github.com/kaikrmen/Hackathon-AI-Agents-With-Amazon-Bedrock), a hackathon backend with agents on Amazon Bedrock and AWS CDK.

## Open source

[AI Connect](https://github.com/tensorpass/aiconnect/pull/362): fixed how the SDK reads inline code in AI answers. Merged, with a test that fails without the fix.

## Work behind closed doors

Most of my work belongs to clients, so here is what changed instead of the code:

- **Pages without a developer.** An MCP server with about 20 tools lets a sales and marketing team publish landing pages from Claude.
- **Answers from internal documents.** A RAG assistant cut onboarding time by 60% and support tickets by 45%.
- **Faster SaaS.** Query tuning and caching made the heaviest endpoints of a B2B product 35% faster.
- **Leads sorted by an agent.** LangGraph and FastAPI save a client more than 20 hours a week.

## How I work

I write the plan first, let Claude Code implement it in small steps, and review every diff. When the AI gets something wrong, I fix the code and then write the missing rule where the next run will see it: the repo instructions, a skill or a CI check.

## For fun

[Yellow Flowers](https://kaikrmen.github.io/Yellow-Flowers/) draws flowers for someone you love, and [Virtual Garden](https://github.com/kaikrmen/Flores-Amarillas-V2) lets you plant sunflowers in 3D and water them until they grow.
