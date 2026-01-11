
## Features

### 🤖 Autonomous Task Execution
- Uses multiple tools to complete complex tasks
- Can browse the web, search, execute code, and manage files
- Continues working until success criteria are met or clarification is needed

### 🔍 Self-Evaluation
- Built-in evaluator agent that assesses work quality
- Compares results against user-defined success criteria
- Provides feedback for iterative improvement

### 🛠️ Comprehensive Tool Suite
- **Web Browsing**: Playwright-based browser automation for navigating and retrieving web content
- **File Management**: Read, write, and manage files in the sandbox directory
- **Web Search**: Google Serper API integration for real-time search
- **Wikipedia**: Access to Wikipedia knowledge base
- **Python REPL**: Execute Python code dynamically
- **Push Notifications**: Send notifications via Pushover API

### 💬 Interactive Web Interface
- Clean, modern Gradio UI
- Real-time conversation display
- Success criteria input
- Reset functionality for new conversations

### 💾 Persistent Memory
- Conversation history maintained across interactions
- Checkpoint-based state management
- Thread-based isolation for multiple sessions

## Prerequisites

- Python 3.8+
- OpenAI API key
- Google Serper API key (for web search)
- Pushover credentials (optional, for notifications)
- Required Python packages (see installation)

## Installation

1. Navigate to the project directory:sh
cd 4_langgraph
