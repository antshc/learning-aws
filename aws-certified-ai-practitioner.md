# AWS Certified AI Practitioner

Learning roadmap for an experienced software engineer preparing for the foundational AWS Certified AI Practitioner (AIF-C01) exam.

## Exam scope

The certification assesses conceptual understanding and appropriate use of AI, ML and generative AI on AWS. Building or training production models is not a prerequisite.

| Domain | Exam weight | Focus |
| --- | ---: | --- |
| AI and ML basics | 20% | Learning types, inference, model lifecycle and metrics |
| Generative AI basics | 24% | Tokens, embeddings, foundation models, strengths and limitations |
| Foundation model applications | 28% | Model selection, prompting, retrieval, adaptation and evaluation |
| Responsible AI | 14% | Bias, fairness, explainability, safety and transparency |
| AI security and governance | 14% | Data protection, access, compliance, monitoring and governance |

Source: [Official AIF-C01 exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html).

## Learning roadmap

Suggested duration: 4 weeks, 5–7 hours per week. Start with the official pretest and adjust according to knowledge gaps.

| Stage | Learn | Practical exercise |
| --- | --- | --- |
| 1. AI and ML fundamentals | Supervised, unsupervised and reinforcement learning; classification, regression, clustering; training, validation, testing and inference; overfitting; precision, recall and F1 | Pick suitable ML approaches for fraud detection, demand forecasting and document classification |
| 2. Generative AI fundamentals | LLMs, multimodal models, tokens, context windows, embeddings, hallucinations, temperature, inference cost | Invoke two foundation models in Bedrock and compare output quality, latency and token consumption |
| 3. Foundation model applications | Prompt engineering, zero/few-shot prompting, RAG, vector retrieval, fine-tuning, tool use, agents and evaluation | Build a small document Q&A application with Bedrock Knowledge Bases; compare retrieval and plain prompting |
| 4. Responsible AI, security and exam practice | Bias, explainability, privacy, prompt injection, access management, encryption, data residency and governance | Test adversarial prompts with Bedrock Guardrails, review permissions, evaluate responses and take practice questions |

## AWS services to recognize

| Service | When to use |
| --- | --- |
| Amazon Bedrock | Access foundation models and develop generative AI applications |
| Bedrock Knowledge Bases | Ground model answers in retrieved organizational data |
| Bedrock Guardrails | Apply configurable safety and content policies to model interactions |
| Bedrock model evaluation | Compare model and application quality |
| Amazon SageMaker AI | Train, customize and deploy ML models |
| SageMaker Canvas | Build certain ML models through a visual interface |
| Amazon Comprehend | Analyze text, entities and sentiment |
| Amazon Textract | Extract text and structured information from documents |
| Amazon Rekognition | Analyze images and video |
| Amazon Transcribe / Polly | Convert speech to text / text to speech |
| Amazon Translate | Translate between languages |
| Amazon Lex | Build conversational interfaces |
| IAM, KMS, CloudTrail, CloudWatch | Manage access, encryption, auditing and operational monitoring |

The official exam guide is authoritative for the in-scope service list; this table highlights common services rather than enumerating every exam topic.

## Key architecture distinctions

- [ ] AI vs ML vs deep learning vs generative AI.
- [ ] Training vs inference; supervised vs unsupervised vs reinforcement learning.
- [ ] Classification vs regression; precision vs recall.
- [ ] Amazon Bedrock vs SageMaker AI.
- [ ] Prompt engineering vs RAG vs fine-tuning.
- [ ] Foundation model vs embedding model vs vector database.
- [ ] Agent vs deterministic workflow.
- [ ] Guardrails vs authorization vs evaluation: safety controls do not replace security boundaries.
- [ ] Cost, latency and quality trade-offs when selecting models.

## Practical case: service desk assistant

```mermaid
flowchart LR
    U[User question] --> A[Application]
    A --> R[Bedrock Knowledge Bases]
    R --> V[Vector index]
    V --> R
    R --> A
    A --> B[Bedrock foundation model]
    B --> A
    A --> U
```

Use a small non-sensitive FAQ collection. Evaluate factual accuracy, source relevance, unsupported claims, inappropriate requests and the cost per answer. Apply scoped IAM permissions and configured safety controls. Clean up cloud resources afterward.

## Exam preparation

| Item | AIF-C01 |
| --- | --- |
| Level | Foundational |
| Duration | 90 minutes |
| Questions | 65 |
| Standard exam fee | USD 100, excluding any applicable taxes or regional adjustments |

- [ ] Review the current official exam guide and the list of in-scope services.
- [ ] Take the official pretest to identify knowledge gaps.
- [ ] Complete relevant Skill Builder courses and hands-on labs.
- [ ] Practice scenario-based questions: select technologies for business requirements rather than memorize service names.
- [ ] Review wrong answers and take the official practice exam.

## Learning resources

- [AWS Certified AI Practitioner — official certification page](https://aws.amazon.com/certification/certified-ai-practitioner/)
- [Official exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html)
- [AWS Skill Builder](https://skillbuilder.aws/)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [Amazon SageMaker AI documentation](https://docs.aws.amazon.com/sagemaker/)

## Beyond the certification

For an AI Solution Architect, continue with hands-on engineering: production RAG, agent orchestration, secure tool access, deployment, observability and evaluation. These go beyond the foundational certification's depth.

- [AWS learning roadmap — Solution Architect](aws-learning-roadmap.md)
- [RAG with AWS Bedrock](https://github.com/antshc/agent-core/blob/main/docs/research/rag-aws-bedrock.md)
- [Vector databases](https://github.com/antshc/agent-core/blob/main/docs/research/vector-databases.md)
- [AgentCore runtime deployment options](https://github.com/antshc/agent-core/blob/main/docs/research/agentcore-runtime-deployment-options.md)
- [Bedrock observability](https://github.com/antshc/agent-core/blob/main/docs/research/bedrock-observability-cloudwatch-vs-langfuse.md)
