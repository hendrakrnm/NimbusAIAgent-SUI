# AI Agent with Nimbus and Groq

## Project Explanation

This project is an AI-powered agent designed to interact with users to check their wallet balances on the Sui blockchain. It leverages the Nimbus Sui Agent Kit to fetch wallet holdings and the Groq API to provide intelligent, conversational responses about the balance. Users can query their wallet balance by simply prompting in the terminal after running the application.

## Expected Output

The expected output is a conversational response from the AI agent, summarizing the user's wallet balance in a user-friendly manner. For balance-related queries, the agent retrieves real-time data from the Sui network and uses AI to explain it clearly.

## Goals and Benefits

The goal of this project is to simplify wallet balance checking by integrating blockchain data retrieval with natural language processing. Benefits include:
- Easy access to wallet information without needing to navigate blockchain explorers.
- Conversational interface for better user experience.
- Real-time data fetching from the Sui testnet.
- Extensible for other wallet-related queries in the future.

## Example Output

When running the LLM CLI and prompting "What's my balance?", the output might look like this:

```
Tanyakan sesuatu ke AI wallet: What's my balance?

Jawaban AI:
Saldo wallet kamu saat ini:
SUI (0x2::sui::SUI) : 1000000000 (decimals 9)
USDC (0x5d4b302506645c37ff133b98c4b50a5ae14841659738d6d733d59d0d217a15) : 50000000 (decimals 6)

Total nilai perkiraan: SUI sekitar 1 SUI, USDC sekitar 50 USDC.
```

(Note: The AI response is in Indonesian as per the system prompt, but can be adjusted.)

## Project Architecture

The project is built with Node.js and uses CommonJS modules. Key components:

- **Dependencies**:
  - `@getnimbus/sui-agent-kit`: For interacting with the Sui blockchain to fetch wallet holdings.
  - `groq-sdk`: For AI-powered responses using Groq's language models.
  - `dotenv`: For environment variable management.

- **Scripts**:
  - `scripts/balance.cjs`: A standalone script to fetch and display wallet assets in JSON format.
  - `scripts/balanceFn.cjs`: A utility function to retrieve balance data as formatted text.
  - `scripts/llmCli.cjs`: An interactive CLI that accepts user prompts, fetches balance if relevant, and uses Groq API to generate responses.

- **Environment Variables** (via .env file):
  - `SUI_PRIVATE_KEY`: Private key for the Sui wallet.
  - `SUI_RPC_URL`: RPC URL for Sui network (defaults to testnet).
  - `AI_API_KEY` or `GROQ_API_KEY`: API key for Groq.

The architecture separates data fetching (via Nimbus) from AI processing (via Groq), allowing for modular and extensible design.

## Architecture Diagram

```mermaid
graph TD
    A[User] --> B[llmCli.cjs - Interactive CLI]
    B --> C{Is query about balance?}
    C -->|Yes| D[balanceFn.cjs - Get Balance Text]
    D --> E[SuiAgentKit - Fetch Holdings]
    E --> F[Sui Blockchain Testnet]
    F --> E
    E --> D
    D --> G[Groq API - Generate AI Response]
    C -->|No| H[Static Response]
    G --> I[Display Response to User]
    H --> I
    J[.env File] --> B
    J --> D
    J --> G
```