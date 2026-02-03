# Modern Calculator

A fully functional, responsive calculator built with HTML, CSS, and JavaScript featuring a modern glassmorphism design.

## Features

### Core Functionality
- **Arithmetic Operations**: Addition, subtraction, multiplication, and division
- **Real-time Display**: Shows current input and previous operations
- **Clear Functions**: AC (All Clear) and DEL (Delete) buttons
- **Decimal Support**: Proper handling of decimal points
- **Error Handling**: Prevents division by zero

### User Interface
- **Modern Design**: Glassmorphism effect with gradient background
- **Responsive Layout**: Works seamlessly on desktop and mobile devices
- **Smooth Animations**: Hover effects and button press animations
- **Color-coded Buttons**: 
  - Numbers: Light gray
  - Operators: Blue
  - Equals: Green
  - Clear: Red
  - Delete: Orange

### Keyboard Support
- **Numbers**: 0-9
- **Decimal Point**: . 
- **Operators**: +, -, *, /
- **Equals**: Enter or =
- **Clear**: Escape
- **Delete**: Backspace

## Files

- `index.html` - Main HTML file (requires server)
- `styles.css` - CSS styling
- `script.js` - JavaScript functionality
- `calculator-standalone.html` - All-in-one standalone version

## Usage

### Option 1: Standalone Version (Recommended)
1. Open `calculator-standalone.html` directly in your web browser
2. No server required - works immediately

### Option 2: Separate Files
1. Start a local web server in the calculator directory
2. Open `index.html` in your browser

### Option 3: Live Server (VS Code)
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html` and select "Open with Live Server"

## Controls

### Mouse/Touch
- Click or tap buttons to input numbers and operations
- Use AC to clear all
- Use DEL to remove last digit

### Keyboard
- **Number Input**: 0-9 keys
- **Decimal**: . key
- **Operations**: +, -, *, / keys
- **Equals**: Enter or = key
- **Clear All**: Escape key
- **Delete Last**: Backspace key

## Technical Details

### Technologies Used
- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with flexbox/grid, animations, and responsive design
- **Vanilla JavaScript**: ES6+ features including classes and arrow functions

### Key Features
- Object-oriented design with Calculator class
- Event delegation for efficient DOM manipulation
- Number formatting with proper thousand separators
- Accessibility considerations with reduced motion support
- Mobile-responsive breakpoints

### Browser Compatibility
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Project Structure
```
calculator/
├── index.html                 # Main HTML file
├── styles.css                 # CSS styling
├── script.js                  # JavaScript functionality
├── calculator-standalone.html  # Standalone version
└── README.md                  # This file
```

## Getting Started

1. Clone or download the project files
2. Open `calculator-standalone.html` in your browser (easiest method)
3. Or run a local server and open `index.html`

## License

This project is open source and available under the MIT License.
