# ArchRecommender

### Budget-Aware Cloud Architecture Advisor

**Master of Science in Information Technology**  
Cloud Computing | Clark University | 2026

[![Try Live Application](https://img.shields.io/badge/TRY_LIVE_APPLICATION-2563EB?style=for-the-badge)](https://d2uhqg28eozzq1.cloudfront.net)
[![View Source Code](https://img.shields.io/badge/VIEW_SOURCE_CODE-24292E?style=for-the-badge&logo=github)](https://github.com/Josh-Rups/Budget-Aware-Cloud-Recommender)

---
- [LinkedIn](https://www.linkedin.com/in/joshuarupiya)
## Table of Contents

1. [Project Overview](#1-project-overview)
2. [The Problem Worth Solving](#2-the-problem-worth-solving)
3. [Why Now: Market and AI Landscape](#3-why-now-market-and-ai-landscape)
4. [How I Built It](#4-how-i-built-it)
5. [See It in Action](#5-see-it-in-action)
6. [Proof It Works](#6-proof-it-works)
7. [Responsible AI](#7-responsible-ai)
8. [Business Impact and What's Next](#8-business-impact-and-whats-next)
9. [About Me and This Project](#9-about-me-and-this-project)
10. [Sources](#10-sources)
11. [AI Use Disclosure](#11-ai-use-disclosure)

## 1. Project Overview

ArchRecommender is a web application I designed and developed to help developers and small teams choose AWS cloud architectures based on their application requirements, budgets, and user priorities.

The application simplifies cloud architecture planning by allowing users to describe what they want to build, set a monthly budget, and compare three architecture options: Serverless (AWS Lambda), Containers (Amazon ECS with AWS Fargate), and EC2 (Amazon Elastic Compute Cloud).

The system evaluates each option based on cost, scalability, availability, management effort, database suitability, and infrastructure control. It provides estimated monthly costs, explains trade-offs, identifies conflicting requirements, and recommends an architecture that best meets the user's needs. Users can also refine their requirements and generate a downloadable architecture decision report.

I built the frontend using HTML, CSS, and JavaScript, and the backend using Python and FastAPI. I used Amazon Bedrock for requirement analysis and recommendation explanations. The application runs on AWS using Lambda, API Gateway, S3, and CloudFront, with infrastructure managed through Terraform.

I was responsible for requirements gathering, system design, development, cloud deployment, user testing, and product improvements.

The result is a working, publicly accessible application that demonstrates my ability to design, build, and deploy cloud-based solutions that address business needs while balancing cost and technical requirements.

## 2. The Problem Worth Solving

Choosing the right cloud architecture is a challenge for developers, startups, and small teams with limited budgets and cloud expertise.

AWS offers multiple ways to deploy an application, but choosing between Serverless, Containers, and EC2 requires an understanding of pricing, scalability, availability, and infrastructure management.

A poor architecture decision can lead to:

- Unexpected monthly cloud expenses.
- Unnecessary infrastructure and maintenance costs.
- Performance and scalability problems.
- Time spent researching and comparing cloud services.
- Expensive architecture changes after deployment.

For example, if a small team has a monthly cloud budget of $100 but selects an architecture that costs $150 per month, it could spend an extra $600 per year.

Existing cloud pricing tools help users estimate costs, but users still need to decide which services and architecture best meet their requirements.

ArchRecommender addresses this problem by bringing architecture selection, cost estimation, requirement analysis, and decision support into one application. It helps teams compare their options and make informed decisions before committing resources to cloud infrastructure.

## 3. Why Now: Market and AI Landscape

### Market Demand

Cloud computing continues to grow as businesses move applications and services to the cloud. Gartner (2025) reported that the global Infrastructure as a Service (IaaS) market reached $171.8 billion in 2024, an increase of 22.5%.

Despite this growth, managing cloud costs remains a major business challenge. According to Flexera (2026), 85% of respondents identified cloud spending management as a top challenge, while estimated wasted cloud spending reached 29%.

These findings support the need for tools that help teams evaluate cloud costs and architecture choices before deployment.

![Top Cloud Challenges in 2026](docs/images/market-chart.png)

*Figure 1. Top cloud challenges in 2026. Data from Flexera (2026).*

### Job Market Relevance

The U.S. Bureau of Labor Statistics (2026) projects an 8% increase in employment for computer network architects between 2025 and 2035, with approximately 9,600 job openings annually.

ArchRecommender demonstrates skills relevant to cloud engineering roles, including infrastructure design, cost management, automation, AWS deployment, and AI-assisted decision-making.

### Existing Solutions and Market Gap

| Solution | Main Purpose | Difference from ArchRecommender |
|---|---|---|
| AWS Pricing Calculator | Estimates AWS service costs | Users define the services and usage to estimate. |
| AWS Cost Explorer | Analyzes AWS spending | Focuses on spending and usage from existing AWS environments. |
| Amazon Q Developer | Provides AI-powered AWS and development assistance | Supports a broader range of development and cloud tasks. |
| ArchRecommender | Supports pre-deployment architecture decisions | Combines application requirements, budgets, architecture comparison, scoring, and trade-off analysis in one guided workflow. |

ArchRecommender complements existing AWS tools rather than replacing them.

### The Role of AI

Generative AI is changing how cloud engineers research services, troubleshoot problems, write code, and plan infrastructure. The release of Amazon Q Developer in 2024 demonstrates this shift (Amazon Web Services, 2024).

ArchRecommender applies AI to requirement analysis and recommendation explanations. The core architecture evaluation relies on defined scoring rules. This design keeps the decision process more transparent and allows users to review recommendations before taking action.

## 4. How I Built It

### System Architecture

ArchRecommender uses a serverless AWS architecture that
separates frontend hosting, backend processing, AI services
and application logic.

#### AWS Infrastructure Architecture

![AWS Infrastructure Architecture](docs/images/aws-infrastructure.png)

*Figure 2. ArchRecommender AWS infrastructure architecture.*

The diagram shows the AWS infrastructure hosting
ArchRecommender, including frontend delivery, backend
processing, AI services, IAM permissions and infrastructure
provisioning through Terraform.

#### Application Logical Architecture

![Application Logical Architecture](docs/images/application-workflow.png)

*Figure 3. ArchRecommender application logical architecture.*

The diagram shows how ArchRecommender processes user
requirements, performs AI-powered analysis, evaluates
architecture options and generates recommendations
with cost comparisons and explanations.

ArchRecommender is a decision-support tool. It recommends
AWS architecture options without automatically provisioning
infrastructure for users.

### Technology Stack and AWS Services

| Technology | Purpose |
|---|---|
| HTML, CSS and JavaScript | Frontend development |
| Python | Backend development |
| FastAPI | REST API and application logic |
| Amazon Bedrock | AI-powered requirement analysis and explanations |
| Amazon Nova Pro | Large language model |
| Amazon S3 | Frontend hosting |
| Amazon CloudFront | Content delivery |
| AWS Lambda | Serverless backend execution |
| Amazon API Gateway | API request routing |
| Terraform | Infrastructure as Code for application deployment |
| Git and GitHub | Version control and project documentation |
| Mermaid | Architecture diagrams |

### Key Design Decisions and Trade-offs

| Design Decision | Reason | Trade-off |
|---|---|---|
| Separate frontend and backend | Easier maintenance and independent updates | Requires API communication |
| Rule-based evaluation | Consistent and measurable recommendations | Requires manual updates to evaluation rules |
| Amazon Bedrock | Understands user requirements and explains recommendations | Adds AI usage costs and external service dependency |
| Estimated cloud pricing | Keeps cost calculations simple | Estimates may differ from actual AWS charges |
| Three architecture options | Makes comparison easier for users | Limits the range of available architectures |
| Static frontend | Reduces hosting costs and complexity | Requires a separate backend for processing |

### Cost Estimation Method

The system estimates monthly AWS costs using predefined
pricing assumptions and application requirements.

These estimates support architecture comparison and budget
planning rather than providing exact AWS billing amounts.
The current version does not retrieve live AWS pricing.

## 5. See It in Action

### Live Application

Explore ArchRecommender and generate cloud architecture
recommendations based on your application requirements,
budget and priorities.

[Launch ArchRecommender](https://d2uhqg28eozzq1.cloudfront.net/)

### Example Use Case

Enter the following application requirements:

- Application: Small e-commerce website
- Monthly budget: $100
- Expected users: 5,000
- Traffic pattern: Variable
- Management preference: Low

ArchRecommender will generate and compare architecture
options, estimate monthly costs and recommend the best
fit with clear explanations and trade-offs.

### Application Walkthrough

#### Application Homepage

Describe your application and set a monthly AWS budget.

![Homepage](docs/images/homepage.png)

*Figure 4. Application homepage and requirements input.*

#### Architecture and Cost Comparison

Compare Serverless, Containers and EC2 architectures.

![Cost Comparison](docs/images/cost-comparison.png)

*Figure 5. Architecture and estimated cost comparison.*

#### Architecture Recommendation

View the recommended architecture, estimated costs,
AWS services and reasons for the recommendation.

![Recommendation](docs/images/architecture-recommendation.png)

*Figure 6. Recommended architecture and explanation.*

#### Conflict Detection

Identify conflicting requirements and budget limitations.

![Conflict Detection](docs/images/conflict-detection.png)

*Figure 7. Conflict detection and budget constraints.*

#### Trade-off Analysis

Review technical trade-offs and budget differences
before confirming an architecture.

![Trade-off Analysis](docs/images/Trade-off-analysis.png)

*Figure 8. Architecture trade-off analysis.*

### Video Demonstration

Watch a short demonstration of ArchRecommender, covering
requirements analysis, architecture comparison, recommendations,
budget conflicts and the final architecture decision.

[![Watch the ArchRecommender Demo](https://img.youtube.com/vi/nCzEQ3QFQZ4/maxresdefault.jpg)](https://youtu.be/nCzEQ3QFQZ4)

[Watch the full video demo on YouTube](https://youtu.be/nCzEQ3QFQZ4)

## 6. Proof It Works

### Usability Testing Methodology

ArchRecommender was evaluated through a pilot test
followed by moderated usability testing with five
participants.

Each participant completed three tasks:

1. Generate a cloud architecture recommendation.
2. Understand the recommendation and its reasoning.
3. Explore alternative architectures and their trade-offs.

The evaluation methods included:

- Task completion rates
- Independent task completion
- Task completion time
- Single Ease Question (SEQ)
- System Usability Scale (SUS)
- Product value assessment
- Moderator observations and participant feedback

The pilot participant was excluded from the final
testing results.

### Usability Testing Results

| Metric | Result |
|:-------|:------:|
| Participants | 5 |
| Total task attempts | 15 |
| Overall task completion | **100%** |
| Independent task completion | **86.7%** |
| Tasks completed independently | 13 out of 15 |
| Tasks completed with assistance | 2 out of 15 |
| Average SUS score | **87.5/100** |
| Average SEQ score | **6.27/7** |
| Very disappointed if the product was unavailable | **100% (5/5)** |


#### Task-Level Results

| Task | Independent Completion | Average SEQ |
|:-----|:----------------------:|:-----------:|
| Generate recommendation | 100% | 6.0/7 |
| Understand recommendation | 80% | 6.2/7 |
| Explore alternatives | 80% | 6.6/7 |

#### Participant SUS Scores

| Participant | SUS Score |
|---|---|
| P1 | 100 |
| P2 | 92.5 |
| P3 | 85 |
| P4 | 77.5 |
| P5 | 82.5 |
| Average | 87.5 |

All five participants completed the assigned tasks.
Two tasks required moderator assistance.

The average SUS score of 87.5 indicates strong perceived usability in this sample. Task completion follows the moderator’s recorded classifications. Independent completion does not necessarily demonstrate full understanding, and some independently classified tasks included moderator prompts. SEQ scores come from the observation log, while SUS scores come from the survey responses.
All five participants also reported that they would
be very disappointed if they could no longer use
the product.

These results provide early evidence of usability and perceived product value within a small test group. They do not establish technical accuracy, actual cost savings, or market-wide demand.

#### SUS Results Chart

![SUS Results](docs/images/sus-results.png)

*Figure 9. System Usability Scale scores for five participants.*

#### Independent Task Completion

![Task Completion](docs/images/task-completion.png)

*Figure 10. Independent task completion rates.*

### Design Improvements Based on User Feedback

User testing helped identify usability issues and
guided further improvements to ArchRecommender.

| Feedback or Observation | Design Improvement |
|---|---|
| Users struggled to locate recommendation explanations | Made recommendation reasoning more visible |
| Users had difficulty finding alternative architectures | Introduced a dedicated side-by-side architecture comparison |
| Budget suitability messages caused confusion | Added clear within-budget and over-budget indicators |
| Users needed clearer information about budget differences | Added a detailed cost and budget summary |
| Users accidentally started a new recommendation | Redesigned the navigation and recommendation workflow |
| Users needed clearer information about technical trade-offs | Added a dedicated Review and Refine stage |

#### Future Improvements

The testing sessions also identified opportunities
for further development:

- Improve the mobile user experience.
- Make budget input instructions clearer.
- Improve guidance when selecting priorities.

These findings helped shape the current product
and identify priorities for future development.

## 7. Responsible AI

### Role of AI in ArchRecommender

ArchRecommender uses Amazon Bedrock with the Amazon
Nova Pro model for two main purposes:

- Analyzing natural language application requirements
  and converting them into structured data.
- Generating clear explanations for architecture
  recommendations and technical trade-offs.

AI does not independently select the recommended
architecture. The system uses a rule-based evaluation
engine to compare architectures based on cost,
scalability, availability, management effort,
database suitability and infrastructure control.

Users can review their requirements, explore
alternatives and make the final architecture decision.

### Privacy and Security

ArchRecommender was designed with the following
privacy and security principles:

- AI requests are processed through the backend
  rather than directly from the browser.
- AWS credentials should remain on the backend
  and never be exposed in frontend code.
- HTTPS protects communication with the hosted
  frontend.
- Users are not required to provide sensitive
  personal information.
- The application does not automatically deploy
  AWS resources or modify user infrastructure.
- Users should avoid entering passwords, API keys
  or confidential business information.

### AI Risks, Bias and Limitations

AI-generated responses may contain inaccurate
information or misunderstand user requirements.

ArchRecommender reduces these risks by:

- Allowing users to review and confirm extracted
  requirements.
- Using rule-based scoring rather than relying
  entirely on AI-generated decisions.
- Detecting conflicting requirements.
- Presenting alternative architectures and their
  trade-offs.
- Keeping users in control of the final decision.

The application also has the following limitations:

- Recommendations are currently limited to AWS.
- Only three main architecture patterns are evaluated:
  Serverless, Containers and EC2.
- Estimated costs may differ from actual AWS charges.
- Evaluation weights may favor certain architecture
  patterns depending on the selected priorities.
- AI-generated explanations may require technical
  verification.

ArchRecommender is a decision-support tool, not a
replacement for professional cloud architecture
assessment or production infrastructure validation.

## 8. Business Impact and What's Next

### Business Value

ArchRecommender helps developers, startups and small
teams make informed cloud architecture decisions
before deploying infrastructure.

The product aims to deliver the following business value:

- Reduce time spent researching AWS services.
- Identify potential budget issues before deployment.
- Reduce unnecessary cloud spending.
- Simplify cloud architecture planning.
- Help teams understand technical and financial trade-offs.
- Reduce reliance on manual architecture comparisons.

By combining AI-powered requirement analysis with
rule-based evaluation, ArchRecommender helps users
make decisions based on both technical requirements
and business constraints.

### Operating Costs and Potential Adoption

ArchRecommender is designed to keep operating costs
low while remaining accessible to developers and
small teams.

The application uses Amazon S3 and CloudFront for frontend hosting, AWS Lambda and Amazon API Gateway for backend execution and API access, and Amazon Bedrock for AI processing. Terraform manages the application infrastructure. Actual operating costs and customer adoption have not been measured in this portfolio.

Operating costs depend on:

- Number of application users.
- Volume of AI requests.
- Backend hosting requirements.
- Data storage and network usage.

Potential early adopters include:

- Independent developers.
- Startups and small businesses.
- Small IT and cloud engineering teams.
- Students learning cloud architecture.

Initial usability testing with five participants
provided early evidence of product usability and
perceived value. Larger-scale testing is needed
to validate market demand and adoption.

### Current Limitations

- Currently supports AWS only.
- Evaluates three main architecture patterns.
- Uses estimated pricing rather than live AWS pricing.
- Does not automatically provision cloud infrastructure.
- AI-generated explanations may require verification.
- Has not been validated under enterprise-scale workloads.


### Future Roadmap

| Phase | Planned Improvements |
|---|---|
| Phase 1 - Product Refinement | Improve mobile responsiveness, navigation and user guidance |
| Phase 2 - Cost Accuracy | Connect to the AWS Pricing API for updated cost estimates |
| Phase 3 - Architecture Expansion | Support additional AWS services and architecture patterns |
| Phase 4 - Automated Terraform Generation | Generate downloadable Terraform configurations for recommended AWS architectures |
| Phase 5 - Security Assessment | Evaluate architecture security risks and recommend improvements |
| Phase 6 - Multi-Cloud Support | Extend recommendations to Microsoft Azure and Google Cloud |
| Phase 7 - Enterprise Features | Introduce user accounts, saved projects and team collaboration |

### Long-Term Vision

The long-term goal is to develop ArchRecommender
into a cloud architecture planning platform that
helps teams evaluate cost, performance, scalability
and security before deploying cloud infrastructure.

## 9. About Me and This Project

I am a Master's student in Information Technology
at Clark University, specializing in Cloud Computing,
with a background in software engineering.

My interests include cloud infrastructure, platform
engineering, cloud architecture, automation and
cloud cost management.

I developed ArchRecommender as my master's capstone
project to apply my academic knowledge and technical
experience to a real-world cloud computing problem.

### Career Goals and Target Role

My primary career goal is to become a Cloud Engineer,
with a long-term interest in Platform Engineering
and Cloud Architecture.

I am particularly interested in designing, building
and managing reliable, scalable, secure and
cost-effective cloud infrastructure.

### Skills Demonstrated

| Skill Area | Skills Applied |
|---|---|
| Cloud Computing | AWS services and cloud infrastructure |
| Cloud Architecture | Serverless, container and EC2 architecture patterns |
| Cloud Cost Management | Budget analysis, cost estimation and FinOps principles |
| Artificial Intelligence | Amazon Bedrock and prompt engineering |
| Backend Development | Python, FastAPI and REST APIs |
| Frontend Development | HTML, CSS and JavaScript |
| System Design | Architecture planning and rule-based decision engines |
| Cloud Deployment | AWS Lambda, Amazon API Gateway, Amazon S3 and CloudFront |
| Infrastructure as Code | Terraform |
| Serverless Computing | AWS Lambda and Amazon API Gateway |
| Version Control | Git and GitHub |
| Product Development | Requirements analysis and feature prioritization |
| User Research | Usability testing, SUS, SEQ and feedback analysis |
| Technical Documentation | Architecture diagrams and project documentation |

### Personal Reflection

Building ArchRecommender gave me the opportunity to apply the knowledge and technical skills I gained during my master's program to a real-world cloud computing problem.

One of my biggest lessons was that choosing a cloud architecture is not simply about selecting the cheapest option. It requires balancing cost, scalability, availability, management effort and business requirements. I learned how different technical decisions can affect both the cost and performance of an application.

This project also helped me gain practical experience with AWS services, Terraform, serverless computing and cloud deployment. I learned how to combine AI with rule-based decision-making while keeping users in control of important technical decisions.

Through user testing, I discovered that building a functional application is not enough. Users must also understand the results and feel confident about their decisions. Their feedback helped me identify problems and improve the application.

Working on this project strengthened my ability to conduct research, solve technical problems and make independent design decisions. It also helped me understand the importance of considering business needs when designing cloud solutions.

ArchRecommender has increased my confidence in building and deploying cloud applications. The experience reinforced my interest in cloud engineering and platform engineering and helped prepare me for my future career.

### Acknowledgments

I would like to thank Professor Jas Gaurav Singh for his 
guidance, support and feedback throughout my capstone project.

I am grateful to Clark University for the knowledge and skills 
I gained during my master's program.

Special thanks to the pilot and usability testing
participants for their time and honest feedback,
which helped me improve ArchRecommender.

### Connect With Me

- [GitHub](https://github.com/Josh-Rups)
- [LinkedIn](https://www.linkedin.com/in/joshuarupiya)


## 10. Sources

Amazon Web Services. (n.d.-a). *Amazon API Gateway*. https://aws.amazon.com/api-gateway/

Amazon Web Services. (n.d.-b). *Amazon Aurora*. https://aws.amazon.com/rds/aurora/

Amazon Web Services. (n.d.-c). *Amazon Bedrock documentation*. https://docs.aws.amazon.com/bedrock/

Amazon Web Services. (n.d.-d). *Amazon CloudFront*. https://aws.amazon.com/cloudfront/

Amazon Web Services. (n.d.-e). *Amazon EC2*. https://aws.amazon.com/ec2/

Amazon Web Services. (n.d.-f). *Amazon Elastic Container Service*. https://aws.amazon.com/ecs/

Amazon Web Services. (n.d.-g). *Amazon Nova documentation*. https://docs.aws.amazon.com/nova/

Amazon Web Services. (n.d.-h). *Amazon RDS*. https://aws.amazon.com/rds/

Amazon Web Services. (n.d.-i). *Amazon S3*. https://aws.amazon.com/s3/

Amazon Web Services. (n.d.-j). *AWS Cost Explorer*. https://aws.amazon.com/aws-cost-management/aws-cost-explorer/

Amazon Web Services. (n.d.-k). *AWS Fargate*. https://aws.amazon.com/fargate/

Amazon Web Services. (n.d.-l). *AWS Lambda*. https://aws.amazon.com/lambda/

Amazon Web Services. (n.d.-m). *AWS Pricing Calculator*. https://aws.amazon.com/aws-cost-management/aws-pricing-calculator/

Amazon Web Services. (n.d.-n). *AWS Well-Architected Framework*. https://aws.amazon.com/architecture/well-architected/

Amazon Web Services. (n.d.-o). *Boto3 documentation*. https://boto3.amazonaws.com/v1/documentation/api/latest/index.html

Amazon Web Services. (2024, April 30). *Amazon Q Developer is now generally available*. https://aws.amazon.com/about-aws/whats-new/2024/04/amazon-q-developer-generally-available/

Brooke, J. (1996). SUS: A quick and dirty usability scale. In P. W. Jordan, B. Thomas, B. A. Weerdmeester, & I. L. McClelland (Eds.), *Usability evaluation in industry* (pp. 189–194). Taylor & Francis.

FastAPI. (n.d.). *FastAPI documentation*. https://fastapi.tiangolo.com/

Flexera. (2026a, March 18). *Flexera finds cloud value is rising while AI waste grows* [Press release]. https://www.flexera.com/about-us/press-center/flexera-finds-cloud-value-is-rising-while-ai-waste-grows

Flexera. (2026b). *What 5 years of Flexera’s State of the Cloud data reveals*. https://www.flexera.com/blog/cloud-cost-optimization/cloud-cost-management-trends/

Gartner. (2025, August 6). *Gartner says worldwide IaaS public cloud services market grew 22.5% in 2024* [Press release]. https://www.gartner.com/en/newsroom/press-releases/2025-08-06-gartner-says-worldwide-iaas-public-cloud-services-market-grew-22-point-5-percent-in-2024

GitHub. (n.d.). *GitHub documentation*. https://docs.github.com/

HashiCorp. (n.d.). *Terraform documentation*. https://developer.hashicorp.com/terraform/docs

MeasuringU. (n.d.). *Single Ease Question (SEQ)*. https://measuringu.com/seq10/

Mermaid. (n.d.). *Mermaid documentation*. https://mermaid.js.org/

Mozilla. (n.d.). *MDN Web Docs*. https://developer.mozilla.org/

Python Software Foundation. (n.d.). *Python documentation*. https://docs.python.org/3/

U.S. Bureau of Labor Statistics. (2026). *Computer network architects*. Occupational Outlook Handbook. https://www.bls.gov/ooh/computer-and-information-technology/computer-network-architects.html

### Primary Research

The following research and evaluation activities were conducted during the development and testing of ArchRecommender:

- Market research and competitor analysis.
- Pilot usability testing.
- Moderated usability testing with five participants.
- Moderator observation logs.
- System Usability Scale (SUS) responses.
- Single Ease Question (SEQ) responses.
- Product value assessment.
- Participant feedback and recommendations.

Participant identities are excluded from this public portfolio to protect their privacy.

## 11. AI Use Disclosure


ArchRecommender is an individual master's capstone project
that I designed, developed, tested and deployed.

I led the project from concept to deployment, including
product design, architecture decisions, application
development, testing and AWS deployment.

ChatGPT was used as a development support tool for code
generation, troubleshooting and documentation. I reviewed,
adapted and tested AI-assisted outputs to meet my project
requirements.

I retained ownership of the project, technical decision-making
and responsibility for the final product.
