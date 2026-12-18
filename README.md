# AWS learning path

A self-paced website for learning AWS from your first login to production architecture: 32 lessons in six levels, from cloud basics to Bedrock and capstone projects.

Every lesson follows the same shape:

1. **The story**: an everyday scenario that explains the idea
2. **Explained simply**: the key concepts
3. **Step by step**: a worked solution
4. **Patterns to remember**: "when you see X, reach for Y"
5. **Hands-on lab**: console steps and copyable CLI commands
6. **Watch your bill**: what the lab costs and how to clean up
7. **Check yourself**: a short quiz

## Services catalogue

A **Services** tab covers 55 AWS services across compute and hosting, containers, storage, databases, networking, app integration, security, DevOps, monitoring, AI/ML and analytics. Each service has:

- a one-line description and an everyday analogy
- when to use it, and what to watch out for
- how you pay
- the Azure equivalent
- interview questions with answers
- a link to the lesson that teaches it hands-on

Services are tagged **Must know**, **Common** or **Good to know** for developer, web and AI roles, and nine **stack recipes** (static site, serverless API, classic web app, microservices, RAG chatbot and more) filter the catalogue to the services each stack uses.

The site also includes a certification route, an Azure / Power Platform to AWS service map, a day-one safety checklist, a glossary and a VPC subnet calculator.

## Levels

| Level | Topic | Lessons |
|---|---|---|
| 1 | Cloud foundations | Cloud basics, Regions and AZs, safe account setup, IAM, CLI, pricing |
| 2 | Core building blocks | EC2, storage, S3, databases, VPC, security groups, Route 53 and CloudFront |
| 3 | Reliable, observable apps | Load balancing and Auto Scaling, Well-Architected, SQS/SNS/EventBridge, monitoring, DR |
| 4 | Serverless and containers | Lambda, serverless API, Step Functions, ECS/Fargate/EKS |
| 5 | Automation, security and scale | IaC, CI/CD, multi-account, security services, advanced networking, cost optimisation |
| 6 | Data, AI and architecture | Analytics, Bedrock, architecture patterns, capstone projects |

## How to use it

It is one self-contained file. Open `index.html` in any browser, or turn on **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root) to get a link. GitHub Pages on a free account needs the repository to be public.

Use the **Dark / Light** button in the top bar to switch themes; your choice is remembered.

Progress, quiz answers and checklist ticks are saved in your browser's local storage only.

## Notes

- Free Tier rules and the certification list were checked against aws.amazon.com in December 2026. AWS changes quickly, so confirm prices, limits and exam versions on the official pages.
- This is an independent study guide, not an official AWS site.
- Lab commands use `ap-south-1` (Mumbai) as the example Region and placeholder IDs such as `sg-0123456789abcdef0`; replace them with your own.
