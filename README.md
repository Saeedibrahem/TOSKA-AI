# 🤖 TOSKA-BOT

<div align="center">

A modern, professional AI assistant chatbot built with Angular 20, featuring a beautiful interface and comprehensive chat history management.

[![Angular](https://img.shields.io/badge/Angular-20.3.0-red.svg)](https://angular.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.2-blue.svg)](https://www.typescriptlang.org/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-green.svg)](https://openai.com/)

</div>

---

## ✨ Features

- 🎨 **Modern UI/UX** - Beautiful, responsive interface inspired by modern AI assistants
- 💬 **Real-time Chat** - Seamless conversation experience with OpenAI GPT-4o-mini
- 📚 **Chat History** - Persistent chat sessions with local storage
- 🔄 **Session Management** - Create, switch, and delete multiple chat sessions
- 📱 **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- ⚡ **Performance** - Built with Angular signals for optimal reactivity
- 🎯 **Accessibility** - WCAG AA compliant with proper ARIA attributes
- 🔒 **Type Safety** - Full TypeScript support with strict type checking

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher)
- **npm** (v9 or higher) or **yarn**
- **Angular CLI** (v20.3.9 or higher)
- **OpenAI API Key** - Get yours from [OpenAI Platform](https://platform.openai.com/api-keys)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/chat-bot.git
   cd chat-bot
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure OpenAI API Key**

   ⚠️ **Important**: For security, you should use environment variables instead of hardcoding the API key.

   Create a `.env` file in the root directory:
   ```env
   OPENAI_API_KEY=your-api-key-here
   ```

   Or update the API key directly in `src/app/app.ts` (not recommended for production):
   ```typescript
   private apiKey = 'your-api-key-here';
   ```

4. **Start the development server**
   ```bash
   npm start
   # or
   ng serve
   ```

5. **Open your browser**
   
   Navigate to `http://localhost:4200/` to see the application.

## 📖 Usage

1. **Start a new conversation**: Click the "New Chat" button or use the `+` icon in the header
2. **Type your message**: Enter your question or message in the input field
3. **Send**: Press Enter or click the send button
4. **View history**: Click the menu icon to open the sidebar and view all chat sessions
5. **Switch sessions**: Click on any session in the sidebar to continue that conversation
6. **Delete sessions**: Click the trash icon next to any session to delete it

## 🛠️ Technologies Used

- **Angular 20** - Modern web framework
- **TypeScript 5.9** - Type-safe JavaScript
- **RxJS** - Reactive programming
- **OpenAI API** - GPT-4o-mini model for AI responses
- **Bootstrap Icons** - Icon library
- **Local Storage** - Chat history persistence

## 📁 Project Structure

```
chat-bot/
├── src/
│   ├── app/
│   │   ├── app.ts              # Main component
│   │   ├── app.html             # Main template
│   │   ├── app.css              # Main styles
│   │   ├── app.config.ts        # App configuration
│   │   ├── openai.service.ts    # OpenAI API service
│   │   ├── openai.model.ts      # TypeScript interfaces
│   │   └── chat-history.service.ts  # Chat history management
│   ├── index.html
│   ├── main.ts                  # Application entry point
│   └── styles.css               # Global styles
├── angular.json                 # Angular configuration
├── package.json                 # Dependencies
└── README.md                    # This file
```

## 🏗️ Development

### Available Scripts

- `npm start` or `ng serve` - Start development server
- `npm run build` or `ng build` - Build for production
- `npm run watch` - Build and watch for changes
- `npm test` or `ng test` - Run unit tests

### Development Server

The development server will automatically reload when you modify source files. The app will be available at `http://localhost:4200/`.

## 🏭 Building for Production

To build the project for production:

```bash
ng build --configuration production
```

The build artifacts will be stored in the `dist/` directory. The production build optimizes the application for performance and speed.

## 🧪 Testing

Run unit tests with Karma:

```bash
ng test
```

## 🔒 Security Note

⚠️ **Important**: Never commit your OpenAI API key to version control. Always use environment variables or a secure configuration service in production applications.

Consider implementing:
- Environment variables for API keys
- Backend proxy to handle API calls
- API key rotation and management

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- [Angular](https://angular.io/) - The web framework
- [OpenAI](https://openai.com/) - For the powerful GPT models
- [Bootstrap Icons](https://icons.getbootstrap.com/) - For the beautiful icons

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

<div align="center">

Made with ❤️ using Angular 20

⭐ Star this repo if you find it helpful!

</div>
