# Alex Morgan - Portfolio Website

A responsive portfolio website for a senior web developer, built with HTML, CSS, and JavaScript, and served using Node.js and Express.

## Features

- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Interactive Elements**: Smooth scrolling, typing effects, hover animations
- **Sections**: Hero, About, Experience, Skills, Projects, Contact
- **Modern UI**: Clean design with gradients and animations
- **Mobile Navigation**: Hamburger menu for mobile devices

## Prerequisites

- Node.js (version 12.0.0 or higher)
- npm (comes with Node.js)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd temp-test-page
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Usage

### Development

To start the development server on `localhost:3005`:

```bash
npm run dev
```

or

```bash
npm start
```

The site will be available at: http://localhost:3005

### Production Deployment

This is a static site served by Express.js. To deploy:

1. Install dependencies: `npm install`
2. Start the server: `npm start`
3. The server will run on the port specified by the `PORT` environment variable, or default to 3005

For production deployment, you can set the PORT environment variable:

```bash
PORT=8080 npm start
```

## Project Structure

```
temp-test-page/
├── index.html          # Main HTML file
├── style.css           # CSS styles
├── script.js           # Client-side JavaScript
├── server.js           # Express.js server
├── package.json        # Node.js dependencies and scripts
└── README.md           # This file
```

## Scripts

- `npm start` - Start the production server
- `npm run dev` - Start the development server (same as start)
- `npm run build` - No build step required (static files)

## Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Node.js, Express.js
- **Styling**: Custom CSS with responsive design
- **Icons**: Font Awesome
- **Fonts**: Google Fonts (Inter)

## Browser Support

This website supports all modern browsers including:
- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## License

ISC