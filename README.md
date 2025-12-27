# UIMorph - Figma → HTML/CSS SaaS UI

UIMorph is a client-ready SaaS web app that converts Figma designs into clean HTML and CSS, using AI-assisted generation refined manually by a senior frontend developer. This tool is intended to accelerate UI development while maintaining production-ready quality.

---

## Features

- Accepts Figma file URL and Personal Access Token
- Fetches frames and design elements via the Figma API
- Converts basic nodes (Text, Rectangle, Frame) into HTML and CSS
- Real-time code output preview
- Clean, modern SaaS-style UI with Tailwind CSS
- AI-assisted, human-refined output for production-ready code

---

## Tech Stack

- **React** for UI
- **Tailwind CSS** for styling
- **Figma API** for design file access
- Modern frontend conventions

---

## Installation & Usage

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/UIMorph.git
cd UIMorph
```

2. **Install dependencies**
```bash
npm install
```

3. **Start the development server**
```bash
npm run dev
```

4. **Open your browser**
```
http://localhost:3000
```

5. **Usage**
- Paste your Figma file URL
- Paste your Figma Personal Access Token (PAT)
- Click **Generate HTML / CSS**
- View the generated HTML/CSS output in the right panel

**Note:** Tokens are used locally. For production SaaS, tokens should be handled securely on the backend.

---

## Project Structure

```
src/
 ├─ components/       # Optional future split
 ├─ App.tsx           # Main app file
 ├─ main.tsx          # Entry point
 └─ index.css         # Tailwind CSS styles
package.json
tailwind.config.js
README.md
```

---

## Contributing

Contributions are welcome! If you want to extend the functionality (React/Svelte output, Tailwind optimization, export features), feel free to submit pull requests.

---

## License

MIT License

