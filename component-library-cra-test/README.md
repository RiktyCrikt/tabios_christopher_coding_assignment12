# Coding Assignment 12 - UI Garden

## Author

Christopher Tabios

## Project Description

This project is a Create React App application that showcases
a custom-built React component library.

The application is built for production using Node.js and
hosted using Nginx inside a Docker container.

## Prerequisites

- Docker Desktop installed and running

## Installation and Setup

### 1. Open the project directory

Open a terminal in the component-library-cra-test directory.

### 2. Build the Docker image

```bash
docker build -t tabios_christopher_ui_garden .
```

### 3. Create and run the Docker container

```bash
docker run -d --name tabios_christopher_coding_assignment12 -p 8083:8083 tabios_christopher_ui_garden
```

### 4. Access the application

Open a web browser and navigate to:

http://localhost:8083

## Docker Configuration

- Image name: tabios_christopher_ui_garden
- Container name: tabios_christopher_coding_assignment12
- Working directory: /tabios_christopher_ui_garden
- Port: 8083
- Web server: Nginx
- Build type: Production

## Stop the Container

```bash
docker stop tabios_christopher_coding_assignment12
```

## Restart the Container

```bash
docker start tabios_christopher_coding_assignment12
```

## Remove the Container

```bash
docker stop tabios_christopher_coding_assignment12
docker rm tabios_christopher_coding_assignment12
```
