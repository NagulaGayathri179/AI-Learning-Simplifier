# AI Learning Simplifier - AI Study Materials Generator

 AI Learning Simplifier is an AI-powered application that helps students and learners generate comprehensive study materials from various sources. Upload documents, provide links, or input text to automatically generate notes, summaries, flashcards, quizzes, and more.

![AI Learning Simplifier Logo](ai_summarizer/client/src/assets/logo.png)

## Features

- **AI-Generated Study Materials**: Transform your content into structured learning materials
- **Multiple Input Options**: Upload files (PDF, DOC, TXT, Images), paste text, or provide links
- **Comprehensive Output**:
  - AI Notes with key points, important terms, and concepts
  - AI Summary with brief and detailed explanations
  - AI Flashcards for effective memorization
  - AI Quizzes to test your knowledge
  - Recommended courses and YouTube resources
- **AI Tutor**: Ask questions about the generated materials for deeper understanding
- **User Authentication**: Secure login and account management
- **Multiple Study Sessions**: Create and manage different study sessions

## Technology Stack

### Frontend
- React.js with Vite
- Tailwind CSS for styling
- Firebase Authentication
- React Router for navigation
- Axios for API requests

### Backend
- Node.js with Express
- Firebase for authentication and storage
- AI integration for content processing

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Firebase account

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/yourusername/ai-summarizer.git
   cd ai-summarizer
   ```

2. Install dependencies for both client and server
   ```bash
   # Install client dependencies
   cd ai_summarizer/client
   npm install

   # Install server dependencies
   cd ../server
   npm install
   ```

3. Set up environment variables
   - Create a `.env` file in the server directory
   - Create a `.env` file in the client directory

4. Start the development servers
   ```bash
   # Start the backend server
   cd ai_summarizer/server
   npm start

   # In a new terminal, start the frontend
   cd ai_summarizer/client
   npm run dev
   ```

5. Open your browser and navigate to `http://localhost:5173`

## Usage

1. **Sign Up/Login**: Create an account or log in to access the application
2. **Create a Study Session**: Click on "New Session" to start
3. **Input Content**: Upload a file, paste text, or provide a link
4. **Generate Materials**: Click "Generate Study Materials" to process your content
5. **Explore Tabs**: Navigate through the different tabs to view your generated materials
6. **Use AI Tutor**: Ask questions about the content to deepen your understanding
7. **Create Multiple Sessions**: Manage different topics or subjects in separate sessions

## User Interface

### Home Page
The main interface where users can:
- Create new study sessions
- View their user profile
- Access the logout functionality by clicking on their profile
- Navigate between different types of study materials using tabs
- Interact with the AI Tutor

### AI Tutor
- Ask questions about the generated materials
- Get AI-powered responses based on the content
- Scroll through chat history
- Clear conversations as needed

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Thanks to all the open-source libraries that made this project possible
- Special thanks to the AI technologies that power the content generation

---

© 2024 AI Learning Simplifier. All rights reserved.
