Frontend Tech Stack Boilerplate
This project serves as a boilerplate for developing web applications using a Python backend with a modern JavaScript frontend. It integrates Flask for the server-side logic and Vite for a fast and efficient frontend development experience. Styling is handled by Tailwind CSS and the DaisyUI component library, which provides a robust theme-switching capability out of the box.

Tech Stack
Backend: Flask - A lightweight WSGI web application framework in Python.

Frontend Build Tool: Vite - A next-generation frontend tooling that provides a faster and leaner development experience.

CSS Framework: Tailwind CSS - A utility-first CSS framework for rapid UI development.

Component Library: DaisyUI - A Tailwind CSS component library that adds component classes like btn, card, etc.

Features
Flask Backend: A simple Flask server is set up to serve the frontend and can be extended with API endpoints.

Vite Frontend: A fast development server with Hot Module Replacement (HMR).

Tailwind CSS Integration: Fully configured Tailwind CSS for utility-first styling.

DaisyUI Components: A rich set of pre-built components to accelerate development.

Theme Switching: A ready-to-use theme switcher that supports light, dark, and system preferences. The system preference automatically adapts to the user's operating system setting.

Prerequisites
Ensure you have the following installed on your system:

Python (3.8 or higher)

Node.js (18.x or higher)

pip (Python package installer)

npm or yarn (Node package manager)

Installation & Setup
Clone the repository:

git clone <your-repository-url>
cd <your-repository-name>

Setup Python Virtual Environment:
It's recommended to use a virtual environment to manage Python dependencies.

# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# On Windows
.\venv\Scripts\activate
# On WSL 2, macOS, or Linux
source venv/bin/activate

Install Python dependencies:

pip install -r requirements.txt

Install Node.js dependencies:
Navigate to your frontend directory (e.g., frontend/) if you have one, or run this from the root.

npm install

Running the Development Servers
To work on the project, you need to run the Flask backend and the Vite frontend development server concurrently.

Start the Flask Backend:
In one terminal, make sure your virtual environment is activated and run:

flask run

The Flask server will typically start on http://127.0.0.1:5000.

Start the Vite Frontend:
In a second terminal, run:

npm run dev

The Vite development server will start on http://localhost:5173 (or another port if 5173 is in use). You will develop the UI by accessing this URL.

Building for Production
When you are ready to deploy, you need to build the frontend assets and have Flask serve them.

Build the Vite project:

npm run build

This command will compile your frontend code and assets into a dist folder.

Serve with Flask:
The Flask application is configured to serve the static files from the dist folder when not in debug mode. You would run the Flask app using a production-ready WSGI server like Gunicorn or Waitress.

Theme Switching
Theme switching is handled by DaisyUI. You can change the theme by setting the data-theme attribute on the <html> element.

Light Theme: data-theme="light"

Dark Theme: data-theme="dark"

To implement the theme switcher, you can use a simple JavaScript snippet to toggle the attribute and save the user's preference in localStorage. The system theme can be detected using the prefers-color-scheme media query.

Example tailwind.config.js for DaisyUI themes:

module.exports = {
  // ... other tailwind config
  plugins: [require("daisyui")],
  daisyui: {
    themes: ["light", "dark"], // Add other themes you want to support
  },
}
