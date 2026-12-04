# Resolve AI 🎧

[![Live demo](https://img.shields.io/badge/Live%20demo-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://resolve-ai-customer-service.streamlit.app/)

A tool-calling customer support agent for an e-commerce store. It answers questions about policies, products and orders by **looking them up with tools instead of guessing**, and it can work through a support email inbox and reply to customers.

## Tools

| Tool | What it does |
|---|---|
| `search_faq(query)` | Searches the FAQ dataset for returns, refunds, payments, shipping and store policies |
| `search_products(query)` | Searches the product catalogue for price, stock status and specs |
| `lookup_order(order_id)` | Gets status, tracking number and total for an order ID (e.g. `ORD-1050`) |
| `lookup_customer_orders(email)` | Lists a customer's orders when they don't have an order ID |
| `get_new_emails()` | Fetches unread emails from the support inbox (Gmail IMAP), filters out no-reply and notification mail, strips links and truncates long bodies |
| `send_email_reply(...)` | Sends a reply to the customer (SMTP) |

## Two workflows

- **Chat:** a customer asks a question and the agent picks the right tool. If they say "my order" without an ID, it asks for their email first.
- **Inbox:** the agent reads unread emails, answers each one using the lookup tools, replies by email, and reports a summary of what it did.

## Guardrails

- **Grounding rule:** the agent must never make up prices or order statuses; those always come from the tools.
- **Turn cap:** `max_turns=5` prevents runaway tool loops.
- **Inbox hygiene:** notification and no-reply senders are skipped; email bodies are cleaned and capped at 1,200 characters before reaching the model.

## Run it

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```
GROQ_API_KEY=...
EMAIL_ADDRESS=your-support-inbox@gmail.com      # only for the inbox workflow
EMAIL_APP_PASSWORD=your-gmail-app-password
```

```bash
streamlit run app.py    # web app
python main.py          # terminal chat
```

## Data

- `data/faq_question_answer_dataset.csv` and `data/products.csv`: public Kaggle e-commerce datasets.
- `data/orders.csv`: synthetic orders made by `scripts/generate_order.py`.

## Limitations

- Search is simple keyword matching with pandas, not semantic retrieval, so unusual wording can miss.
- In the inbox workflow, replies are sent **without human approval**. Use a test inbox, or add a review step before production use.

**Stack:** Python · aisuite · Groq · pandas · Streamlit · IMAP/SMTP
