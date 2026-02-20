# 🎉 Soc Ops – Break the Ice with Bingo!

**Transform awkward mixers into engaging conversations.** Soc Ops is a social Bingo game that gets people talking, laughing, and connecting at your next event.

🎯 **How it works:** Each player gets a unique Bingo board filled with icebreaker prompts. Race to find people who match each square—"Has traveled to 3+ countries," "Speaks multiple languages," "Has a pet with an unusual name"—and be the first to get 5 in a row!

Perfect for team events, conferences, meetups, and any gathering where you want people to actually meet each other.

---

## ✨ Features

- 🎲 **Randomized boards** – Every player gets a unique game board
- 📱 **Mobile-friendly** – Play on any device, no app required
- 🎨 **Easy customization** – Add your own questions in minutes
- 🚀 **Zero setup** – Works instantly, no backend needed
- ⚡ **Lightning fast** – Built with React + Vite + TypeScript

---

## 🚀 Quick Start

### Prerequisites
- [Node.js 22](https://nodejs.org/) or higher

### Get Started in 60 Seconds

```bash
# Clone and install
git clone <your-repo-url>
cd my-bingo
npm install

# Start the dev server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) and start playing!

---

## 🎨 Customize Your Game

### Add Your Own Questions

Edit [`src/data/questions.ts`](src/data/questions.ts) to create custom prompts for your event:

```typescript
export const questions: string[] = [
  'Has worked remotely from another country',
  'Knows how to juggle',
  'Has met a celebrity',
  // Add 24+ questions total (center square is always free!)
]
```

💡 **Tip:** Questions work best when they spark conversation. Avoid yes/no questions—go for stories!

### Deploy Your Custom Game

```bash
npm run build
```

Automatically deploys to GitHub Pages when you push to `main`. Share the link with your players!

---

## 🎓 Learning Resources

New to the project? Start here:

👉 **[Follow the Lab Guide](.lab/GUIDE.md)** – Step-by-step workshop for setting up and customizing the game  
📚 **[Copilot Instructions](.github/copilot-instructions.md)** – Development patterns and architecture guide

---

## 🛠️ Tech Stack

- **React 18** – Component-based UI
- **TypeScript** – Type-safe development
- **Vite** – Lightning-fast build tool
- **Tailwind CSS v4** – Modern styling with zero config
- **Vitest** – Unit testing
- **GitHub Pages** – Free hosting

---

## 🤝 Contributing

Found a bug? Have an idea? Contributions are welcome!

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## 📝 License

This project is licensed under the MIT License – see [LICENSE](LICENSE) for details.

---

## 💬 Support

Questions? Check out [SUPPORT.md](SUPPORT.md) or open an issue.

**Happy mixing! 🎊**
