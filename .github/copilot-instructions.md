# Alex Morgan Portfolio Website

Alex Morgan's portfolio website is a responsive web application built with HTML5, CSS3, and JavaScript, served by an Express.js server. This is a static website with no build process required.

Always reference these instructions first and fallback to search or bash commands only when you encounter unexpected information that does not match the info here.

## Working Effectively

### Prerequisites and Environment Setup
- Node.js version 12.0.0 or higher (tested with v20.19.4)
- npm (comes with Node.js, tested with v10.8.2)

### Quick Setup and Validation
1. Install dependencies: `npm install` -- completes in <1 second (installs 67 packages)
2. No build step required: `npm run build` -- outputs "Static site - no build step required" instantly
3. Start development server: `npm start` or `npm run dev` -- starts Express server on port 3005 in <2 seconds
4. Access the website: http://localhost:3005

### Server Operations
- **Start server**: `npm start` or `npm run dev` (both commands are identical)
- **Default port**: 3005 (configurable via PORT environment variable)
- **Production deployment**: `PORT=8080 npm start`
- **Server startup time**: Typically <2 seconds
- **Server output**: "Server is running on http://localhost:3005"

## Validation Requirements

### CRITICAL: Manual Testing After Changes
ALWAYS perform these complete user scenarios after making any changes to ensure functionality:

1. **Theme Toggle Validation**:
   - Load http://localhost:3005
   - Click the theme toggle button (sun/moon icon in header)
   - Verify the page switches between light and dark themes
   - Verify theme preference persists (stored in localStorage)

2. **Navigation Testing**:
   - Click each navigation link (About, Experience, Skills, Projects, Contact)
   - Verify smooth scrolling to the correct section
   - Verify navigation links highlight when section is active

3. **Contact Form Testing**:
   - Scroll to contact section
   - Fill in all form fields (Name, Email, Subject, Message)
   - Click "Send Message" button
   - Verify "Thank you for your message! I'll get back to you soon." alert appears
   - Verify form clears after submission
   - Test form validation by submitting with empty fields

4. **Responsive Design Testing**:
   - Resize browser window to mobile size (≤768px)
   - Verify hamburger menu appears in navigation
   - Test mobile navigation functionality
   - Verify layout adapts correctly

### Expected Performance
- **Page load time**: <2 seconds
- **Navigation transitions**: Smooth scrolling, no delays
- **Form submission**: Instant response with alert dialog
- **Theme switching**: Instant visual change

## Common Tasks

### Development Workflow
- Always run `npm install` first after cloning
- Start with `npm start` for development
- Test functionality with manual scenarios above
- No linting or testing infrastructure currently configured

### File Structure Overview
```
temp-test-page/
├── index.html          # Main HTML file (portfolio content)
├── style.css           # CSS styles with responsive design and dark/light themes
├── script.js           # Client-side JavaScript (navigation, theme toggle, form handling)
├── server.js           # Express.js server configuration
├── package.json        # Node.js dependencies and scripts
└── README.md           # Documentation
```

### Key Files and Their Purpose
- **server.js**: Express server that serves static files from the root directory
- **index.html**: Single-page portfolio with sections for hero, about, experience, skills, projects, and contact
- **style.css**: Contains CSS variables for theming, responsive breakpoints, and all visual styling
- **script.js**: Handles smooth scrolling navigation, dark/light theme toggle, mobile menu, and contact form submission

### Dependencies
- **Express ^5.1.0**: Only production dependency for serving static files
- No build tools, bundlers, or frontend frameworks
- External dependencies loaded via CDN:
  - Google Fonts (Inter font family)
  - Font Awesome 6.0.0 for icons

## Timing and Performance Guidelines

### Command Timing (Never Cancel These)
- `npm install`: <1 second - NEVER CANCEL, wait for completion
- `npm run build`: Instant (just echoes message)
- `npm start`: <2 seconds to start server
- No long-running build processes exist

### Development Server
- Server starts quickly on localhost:3005
- No hot reload - restart server after server.js changes
- Static files served directly, changes visible on browser refresh

## Troubleshooting

### Common Issues and Solutions
- **Port 3005 already in use**: Change PORT environment variable or kill existing process
- **Dependencies missing**: Run `npm install`
- **Server not responding**: Check if server process is running, restart with `npm start`
- **Theme not switching**: Check browser console for JavaScript errors
- **Form not submitting**: Verify all fields are filled, check for JavaScript errors

### External Dependencies
- Font loading may fail in restricted environments (Google Fonts, Font Awesome CDN)
- Website functions without external fonts but appearance will differ
- No impact on core functionality

## Browser Support
- Chrome 60+
- Firefox 60+  
- Safari 12+
- Edge 79+
- Responsive design works on mobile devices

## License
ISC License