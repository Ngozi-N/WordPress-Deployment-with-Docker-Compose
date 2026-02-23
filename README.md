# Cloudboosta WordPress Deployment with Docker Compose

## Project Overview

This project demonstrates how to deploy a WordPress application locally 
using Docker Compose.

The objective is to containerize WordPress and MySQL to create a 
consistent, reproducible development environment that eliminates 
operating system compatibility issues among developers.

The setup ensures:
- Service isolation
- Persistent storage
- Internal networking
- Environment-based configuration

## Architecture

- WordPress runs in a container using the official image.
- MySQL runs in a separate container.
- Docker networking enables inter-service communication.
- Named volumes persist database and WordPress data.

## Technologies Used

- Docker
- Docker Compose
- WordPress (Official Image)
- MySQL 8.0

## How to Run the Project

1. Clone the repository

git clone <repo-url>
cd cloudboosta-wordpress

2. Start the containers

docker compose up -d

3. Open browser

http://localhost:8080

## Environment Variables

The application uses environment variables stored in the `.env` file:

MYSQL_ROOT_PASSWORD
MYSQL_DATABASE
MYSQL_USER
MYSQL_PASSWORD

This prevents hardcoding credentials inside the compose file.

## Data Persistence

Named volumes are used:

- db_data → MySQL database files
- wp_data → WordPress content (themes, uploads, plugins)

This ensures data is preserved even if containers stop.

## Learning Outcomes

Through this project, I practiced:

- Container orchestration with Docker Compose
- Service dependency management
- Internal Docker networking
- Persistent storage using volumes
- Environment-based configuration
- Local development reproducibility