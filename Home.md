# Welcome to the R.E-Project Wiki!

This is a Django-based web application for managing tasks, built with a PostgreSQL backend and deployed on Render. Whether you're a user or a developer, this Wiki provides everything you need to get started, contribute, or deploy your own instance.

## Overview

TaskTracker is a task management application designed to help users create, track, and manage tasks efficiently. It uses Django for the backend, PostgreSQL for persistent storage, and Bootstrap 5 (via Crispy Forms) for a clean, responsive UI. Locally, it runs with a development server, while in production, it’s deployed on Render with Gunicorn and a PostgreSQL database.

## Features

- **Task Management**: Create, edit, and delete tasks with titles and descriptions.
- **User Authentication**: Custom user model (`base.User`) for login and profile management.
- **Profile Pictures**: Upload and update user profile images (locally served, with plans for Render support).
- **Responsive Design**: Built with Bootstrap 5 for mobile and desktop compatibility.
- **Persistent Storage**: PostgreSQL database for robust data management.
- **Deployment Ready**: Configured for Render with Docker and Gunicorn.

## Installation

### Prerequisites

- Python: 3.13+
- PostgreSQL: 17+ (local database)
- Git: For cloning the repository
- Docker: Optional, for Render deployment
- Render Account: For hosting (optional)

### Local Setup

#### Clone the Repository:

```bash
git clone https://github.com/yourusername/TaskTracker.git
cd TaskTracker
