# LLM Prompt Router

This is a Prompt Router service using LLMs.

## Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd llm-prompt-router
    ```

2.  **Environment Variables:**
    Copy the `.env.example` file to `.env` and configure your keys.
    ```bash
    cp .env.example .env
    ```
    Edit `.env` and add your `GROQ_API_KEY`.

3.  **Run with Docker (Interactive terminal):**
    Make sure you have Docker and Docker Compose installed.
    ```bash
    docker-compose run --build --rm prompt-router
    ```

4.  **Run Locally (Without Docker):**
    Install Node.js dependencies:
    ```bash
    npm install
    ```
    Start the service:
    ```bash
    node app.js
    ```

## Design Explanation

The service uses Node.js and integrates with Groq to serve fast generation, effectively routing prompts to the correct handler based on the classifier's output.

## Running Tests

To run evaluating tests, check the `route_log.jsonl` log file afterwards:
```bash
node test.js
```
