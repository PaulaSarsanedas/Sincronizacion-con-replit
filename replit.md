# Sincronización con Replit

## Overview
This is a practice project for a Programming Environments course ("Práctica de Entornos de Programación"). The project demonstrates successful synchronization between a GitHub repository and Replit.

## Project Structure
- `index.html` - Main web page displaying project status
- `server.py` - Simple Python HTTP server to serve the web page
- `README.md` - Original project description
- `.replit` - Replit configuration file
- `.gitignore` - Git ignore patterns for Python

## Technology Stack
- **Language**: Python 3.11
- **Web Server**: Python's built-in http.server module
- **Frontend**: HTML, CSS, JavaScript

## Current State
The project is fully functional and running. The web server serves a simple status page that confirms successful synchronization and setup in the Replit environment.

## Recent Changes
- 2025-11-20: Initial setup for Replit environment
  - Added index.html with status page
  - Created Python HTTP server
  - Configured workflow for port 5000
  - Added .gitignore for Python

## Running the Project
The project runs automatically via the "Web Server" workflow, which starts the Python server on port 5000. The server is configured to:
- Bind to 0.0.0.0:5000 for Replit's proxy compatibility
- Disable caching for development
- Serve the index.html page

## Deployment
The project is configured for static deployment on Replit, serving the HTML content directly.
