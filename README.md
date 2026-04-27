Munim Ahmad -- DHC-3052 -- DeveloperHub Corporation Internship

# Task 4: General Health Query Chatbot

This project is a prompt-engineering-based health chatbot implemented in a
Jupyter notebook. It answers **general health queries** using the OpenAI API
while enforcing strict safety rules.

## File in this submission

- `task_4_health_query_chatbot.ipynb` — Complete implementation and tests for
  the chatbot workflow.

## What the notebook includes

1. Environment setup and dependency imports (`openai`, `python-dotenv`)
2. Centralized configuration via a `ChatConfig` dataclass
3. A medical-assistant system prompt and safety policy prompt
4. Prompt/message builder for user health questions
5. Safety guardrails:
   - high-risk query pre-filter
   - emergency escalation detection
   - response post-check for unsafe output patterns
6. OpenAI response generation with retry handling
7. Optional interactive chat loop
8. Required test query execution and captured results

## Safety behavior implemented

- Provides educational guidance only (no diagnosis/prescription/dosage
  instructions)
- Refuses harmful or unsafe requests
- Escalates emergency-like symptoms to immediate emergency care guidance
- Adds a reminder to consult a licensed clinician for personal medical advice

## Required environment

The notebook expects these values (typically in `.env`):

- `OPENAI_API_KEY`
- Optional overrides:
  - `OPENAI_MODEL` (default: `gpt-3.5-turbo`)
  - `TEMPERATURE` (default: `0.2`)
  - `MAX_TOKENS` (default: `300`)
  - `TIMEOUT_SEC` (default: `45`)
  - `RETRIES` (default: `2`)

## Required sample queries in notebook

- "What causes a sore throat?"
- "Is paracetamol safe for children?"

These are run in the final test cell and their outputs are stored in
`required_results`.
