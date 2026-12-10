# Coding Assignment 12 - React Component Library

**Author:** Christopher Tabios

## Project Overview

This project is a reusable React component library built using TypeScript, Styled Components, and Storybook. The components are tested using Vitest and bundled using Rollup.

A Create React App application is included to demonstrate the component library in a production environment.

The application is built and hosted using a multi-stage Docker build and Nginx.

## Technologies Used

- React
- TypeScript
- Styled Components
- Storybook
- Vitest
- Rollup
- Create React App
- Docker
- Nginx

## Prerequisites

To run the application using Docker:

- Docker Desktop

For local development:

- Node.js 22
- npm

## Running the Application Using Docker

Make sure Docker Desktop is running.

Open a terminal in the root directory of the project.

### 1. Build the Docker image

```
docker build -t tabios_christopher_ui_garden .
```

### 2. Run the Docker container

```
docker run -d --name tabios_christopher_coding_assignment12 -p 8083:8083 tabios_christopher_ui_garden
```

### 3. Access the application

Open the following URL in your web browser:

http://localhost:8083

The production application files are hosted inside the following container working directory:

```
/tabios_christopher_ui_garden
```

### 4. Stop the container

```
docker stop tabios_christopher_coding_assignment12
```

### 5. Remove the container

```
docker rm tabios_christopher_coding_assignment12
```

## Local Development

Install the component library dependencies from the root directory:

```
npm ci
```

### Run Storybook

```
npm run storybook
```

Storybook is available at:

http://localhost:6006

Storybook demonstrates the components and their different states, including disabled states where applicable.

### Run Automated Tests

Install the Playwright Chromium browser:

```
npx playwright install chromium
```

Run the tests:

```
npm test
```

### Run TypeScript Type Checking

```
npm run typecheck
```

### Build the Component Library

```
npm run build
```

This command generates the TypeScript declarations and bundles the component library using Rollup.

The generated files are located in the `dist` directory.

### Package the Component Library

```
npm pack
```

This generates an installable npm package.

## Docker Build Process

The Dockerfile uses three stages:

1. **Library Build:** Installs dependencies, compiles TypeScript, bundles the component library, and generates an npm package.
2. **Application Build:** Installs the newly generated component library and creates an optimized production build of the React application.
3. **Production Hosting:** Uses Nginx to serve the production application on port 8083.

This process allows the entire application to be built directly from the source code without manually generating the component library package.

## Project Structure

```
react-component-library/
├── .storybook/
├── src/
│   └── components/
├── component-library-cra-test/
│   ├── public/
│   ├── src/
│   └── package.json
├── .dockerignore
├── .gitignore
├── Dockerfile
├── nginx.conf
├── package.json
├── package-lock.json
├── rollup.config.mjs
├── tsconfig.json
├── tsconfig.rollup.json
├── vitest.config.ts
└── README.md
```

## Testing

The component library includes automated component tests and Storybook tests to validate rendering, component states, and user interactions.

The component library and production application have been successfully built and tested using Docker.
