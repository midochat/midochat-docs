# MidoChat Documentation

[MidoChat](https://midochat.com) is an AI-powered chat platform that provides intelligent assistant services for information retrieval, Q&A, and daily productivity.

## Features

- **Multi-Model AI Support** — DeepSeek, OpenAI, Moonshot, and more
- **Real-Time Web Retrieval** — Up-to-date answers powered by live web data
- **Cross-Platform Access** — Web, mobile, and API
- **Content Verification** — AI responses cross-referenced with authoritative sources

## Architecture Overview

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Frontend   │────▶│   Backend    │────▶│  AI Models   │
│  React/Next  │     │   Node.js    │     │  Multi-API   │
└──────────────┘     └──────┬───────┘     └──────────────┘
                            │
                     ┌──────▼───────┐
                     │  Web Data    │
                     │  Retrieval   │
                     └──────────────┘
```

- **Frontend:** React / Next.js
- **Backend:** Node.js, Python
- **AI Integration:** Multi-provider API gateway (DeepSeek, OpenAI, Moonshot)
- **Data Pipeline:** Real-time web content retrieval via proxy infrastructure (RAG)

## How It Works

1. User sends a question through the MidoChat interface
2. Backend analyzes the query and determines if real-time web data is needed
3. If needed, the system retrieves relevant public web content
4. Retrieved content is processed and used as reference context
5. AI model generates a response informed by both training data and real-time context
6. Response is delivered to the user

## API Reference

### Chat Endpoint

```
POST /api/chat
Content-Type: application/json

{
  "message": "What is the latest price of iPhone 16?",
  "model": "deepseek",
  "web_search": true
}
```

### Response Format

```json
{
  "reply": "Based on current data...",
  "sources": [
    { "title": "Source Title", "url": "https://..." }
  ],
  "model": "deepseek"
}
```

## Getting Started

Visit [midochat.com](https://midochat.com) to try our service.

## Contact

- Website: [midochat.com](https://midochat.com)
- Email: zhangzijian@midochat.com
- GitHub: [github.com/midochat](https://github.com/midochat)

## License

MIT
