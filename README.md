# Mike Hesse

**Agentic AI Engineering**  
Staff Engineer & Team Lead at Provision Analytics · Principal Consultant at Bedrock IT  
Calgary, Alberta · BSc Computer Science, BComm · ex-Thoughtworks

I practice agentic AI engineering: a new way to build software, held to the same standards. I've spent nearly 25 years solving technical and business problems, building software where mistakes are expensive: pipelines, mining, energy, clinical trials, telecom, banking and education. I trained in both computer science and commerce, so I start with the business problem and work back to the architecture. Earlier, I was a lead consultant at Thoughtworks, and agile practices and test-first delivery have stayed with me since.

Most of my client work lives in private repositories, so this profile is where I'm starting to share the patterns and tooling behind it.

## Projects

- **[scoped-google-drive-mcp](https://github.com/mwhesse42/scoped-google-drive-mcp)** · C# / .NET MCP server that gives an AI agent access only to the Google Drive files and folders you share with it. Google's official Drive MCP server asks for read access to your whole Drive; this one signs in as a Google service account, so access is granted and revoked through Drive sharing. It has a read-only mode, unit tests against a mocked Drive client, and CI.
  - Write-up: [I treated Claude like a coworker: shared one folder, nothing else](https://www.linkedin.com/pulse/i-treated-claude-like-coworker-shared-one-folder-nothing-hesse-qzxyc/)

## What I'm doing now

**Provision Analytics** · Staff Engineer & Team Lead · Sept 2026 – Present

I lead the team and help set our technical direction. On my own work I go fully agentic: agents do the building through a workflow I designed, and I direct it and sign off on every result.

- **Specs first.** Work starts from a written spec the team can review, before any code is written.
- **Tests as evidence.** A new test only counts if it fails on the unfixed code for the right reason.
- **Fresh-context review.** Separate agents review the change without having written it.
- **Human sign-off.** Nothing is committed until a person has checked the change.

Stack: React · C# / .NET · Azure · Kubernetes · Docker · Playwright

**Bedrock IT Ltd.** · Founder & Principal Consultant · 2006 – Present

My consulting company: full-stack custom software, from C#/.NET back ends on AWS and Azure to React and TypeScript front ends, plus helping teams adopt agentic AI development. It's also where side projects like the MCP server below get built.

## Work with me

Through Bedrock IT I take on selected consulting work: full-stack custom software on C#/.NET and React, and helping teams adopt agentic AI development: written specs, tests first, and agent review before human approval. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/mwhesse/).

## How I work

- **Treat the AI workflow as a system.** Measure where it fails, fix the stage that should have caught it, and only change the process when the evidence says so.
- **Bring the team along.** As a team lead I care about how we build with AI, not just the tooling: workflows, review standards, and the trust model between people and agents.
- **Architecture first, AI for throughput.** Agents write code quickly, so the system design has to be clear enough to keep them on track.
- **Tests are the contract.** TDD with 80–90%+ backend coverage on most of my projects, and now AI-generated test suites with a human reviewing them.
- **Talk to the business.** I work with stakeholders to turn operational problems into clear, buildable work and deliver it iteratively.

## Core technologies

- **AI engineering:** Claude Code, Anthropic API, multi-agent workflows
- **Application:** C# / .NET, TypeScript, React, Node.js, PostgreSQL
- **Cloud & infra:** AWS (Lambda, CDK, Cognito, Aurora), Azure, Kubernetes, Docker
- **Quality:** Playwright, TDD, CI/CD

AWS Solutions Architect – Associate · AWS Developer – Associate · AWS Cloud Practitioner

## Selected work

- **CovarsaDx: TrialPath.** Led the architecture of a cloud clinical trial management platform and introduced AI-assisted development (ChatGPT and Claude) into the team's delivery.
- **Nutrien: Minesight.** Backend lead, with some front-end work, on an offline-capable mine-operations app running across multiple potash mines.
- **TC Energy: Feature Assessment simulator.** Serverless HPC design that fans pipeline integrity simulations out across AWS.
- **Shaw Communications: shaw.ca.** Architected the microservices foundation for Shaw's digital eCommerce experience.
- **Calgary Board of Education: Iris.** Teaching and learning platform reaching 120,000 students and 23,000 teachers.

## Connect

[LinkedIn](https://www.linkedin.com/in/mwhesse/)
