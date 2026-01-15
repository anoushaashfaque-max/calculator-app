# Calculator Pro

A modern, responsive calculator built with React and Vite. Features a sleek dark theme with smooth animations and intuitive user interface.

## 🚀 Features

- **Basic Arithmetic Operations**: Addition, subtraction, multiplication, and division
- **Advanced Functions**:
  - Percentage calculation
  - Decimal point support
  - Clear (AC) and Delete functionality
  - Double zero (00) button for quick input
- **Error Handling**: Displays "Error" for invalid mathematical expressions
- **Modern UI**: Dark theme with gradient background and glowing effects
- **Responsive Design**: Works on various screen sizes
- **Smooth Animations**: Hover effects and transitions for better user experience

## 🛠️ Tech Stack

- **Frontend**: React 19.1.0
- **Build Tool**: Vite 7.0.4
- **Styling**: CSS with modern gradients and transitions
- **Linting**: ESLint with React-specific rules

## 📁 Project Structure

```
calculator-proj/
├── public/
│   └── vite.svg
├── src/
│   ├── Components/
│   │   └── Cal/
│   │       ├── Cal.jsx      # Main calculator component
│   │       └── Cal.css      # Calculator styling
│   ├── App.jsx              # Root component
│   ├── main.jsx             # Application entry point
│   └── index.css            # Global styles
├── package.json
├── vite.config.js
└── README.md
```

## 🏃‍♂️ Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd calculator-proj
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

### Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint for code quality checks

## 🎨 Styling

The calculator features a modern dark theme with:
- Black gradient background
- Glowing white box shadow
- Circular buttons with hover animations
- Clean typography with white text on dark backgrounds

## 🔧 Component Structure

### Cal Component
- **State Management**: Uses React's `useState` hook for input handling
- **Event Handlers**:
  - `handleClick`: Appends values to input
  - `handleClear`: Resets calculator
  - `handelDel`: Removes last character
  - `handleEq`: Evaluates expression using JavaScript's `eval()`


