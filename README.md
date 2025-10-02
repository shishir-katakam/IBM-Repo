# AI Study Buddy

A modern web application that leverages artificial intelligence to enhance the learning experience through personalized explanations, intelligent summarization, interactive quizzes, and adaptive flashcards.

## Features

- **Intelligent Explanations**: Get detailed explanations tailored to your learning level
- **Smart Summarization**: Automatically extract key points from any text content
- **Interactive Quizzes**: Generate multiple-choice questions with immediate feedback
- **Adaptive Flashcards**: Create study cards optimized for memory retention
- **Progress Tracking**: Monitor your learning journey with persistent statistics
- **Modern Interface**: Clean, responsive design with dark/light theme support

## Installation

### Prerequisites

- Node.js (version 18 or higher)
- Google Gemini API key

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/shishir-katakam/study-buddy.git
   cd study-buddy
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables:
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` and add your API key:
   ```
   GEMINI_API_KEY=your_api_key_here
   PORT=3000
   ```

4. Start the application:
   ```bash
   npm start
   ```

5. Open http://localhost:3000 in your browser

## API Endpoints

| Endpoint | Method | Description |
|----------|---------|-------------|
| `/api/explain` | POST | Generate topic explanations |
| `/api/summarize` | POST | Summarize text content |
| `/api/quiz` | POST | Create quiz questions |
| `/api/flashcards` | POST | Generate flashcards |
| `/api/status` | GET | Check service status |

## Technology Stack

- **Backend**: Node.js, Express.js
- **Frontend**: JavaScript, CSS3, HTML5
- **AI Integration**: Google Gemini API
- **Storage**: Local Storage for client-side persistence

## Usage

### Getting Explanations
Select your learning level and enter a topic to receive detailed explanations with examples and context.

### Creating Summaries
Input any text content to generate concise summaries with extracted key points.

### Taking Quizzes
Generate multiple-choice questions from study material and track your performance.

### Making Flashcards
Convert topics or content into front/back flashcard pairs for effective memorization.

## Configuration

### Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `GEMINI_API_KEY` | Yes | - | Google Gemini API key |
| `PORT` | No | 3000 | Server port |
| `NODE_ENV` | No | development | Environment mode |

### Rate Limiting

The application implements rate limiting of 100 requests per hour per IP address to ensure fair usage and prevent abuse.

## Browser Support

- Chrome 88+
- Firefox 85+
- Safari 14+
- Edge 88+

## License

ISC License

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request