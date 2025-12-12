# Draw Signature App

A simple and intuitive signature drawing application built with React, TypeScript, and Vite. Draw your signature or any freehand drawing directly on the canvas using your mouse.

## Features

- 🖊️ **Freehand Drawing** - Draw smoothly with your mouse
- 🎨 **Clean Canvas** - Simple white canvas with black border
- 📱 **Responsive** - Works on desktop browsers
- ⚡ **Fast & Lightweight** - Built with Vite for optimal performance
- 🔧 **TypeScript** - Type-safe code for better development experience

## Technologies

- **React 18.3.1** - UI library
- **TypeScript 5.2.2** - Type safety
- **Vite 5.3.1** - Build tool and dev server
- **HTML5 Canvas** - Drawing functionality

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd draw_Signature-app
```

2. Install dependencies:

```bash
npm install
```

## Usage

1. Start the development server:

```bash
npm run dev
```

2. Open your browser and navigate to the URL shown in the terminal (usually `http://localhost:5173`)

3. Click and drag on the canvas to draw your signature

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint to check code quality

## Project Structure

```
draw_Signature-app/
├── src/
│   ├── App.tsx          # Main application component
│   ├── App.css          # Application styles
│   ├── main.tsx         # Application entry point
│   └── index.css        # Global styles
├── public/              # Static assets
├── package.json         # Project dependencies
└── README.md           # This file
```

## How It Works

The application uses HTML5 Canvas API to capture mouse movements and draw lines. The drawing functionality:

- Uses `getBoundingClientRect()` for accurate coordinate calculation
- Handles mouse events (mousedown, mousemove, mouseup)
- Draws smooth lines with rounded line caps
- Maintains drawing state during mouse drag

## Future Enhancements

Potential features that could be added:

- Touch support for mobile devices
- Clear/Reset button
- Different brush sizes and colors
- Save/Download signature as image
- Undo/Redo functionality
- Local storage persistence

## License

This project is private and for educational purposes.

## Author

**Tamara Tava**

- LinkedIn: [https://www.linkedin.com/in/tamara-tava/](https://www.linkedin.com/in/tamara-tava/)
