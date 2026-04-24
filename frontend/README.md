# TODO App - Frontend

This is the frontend for the full-stack TODO application, built with React, Vite, and Tailwind CSS.

## Getting Started

Follow these steps to set up and run the frontend application:

### Prerequisites
- [Node.js](https://nodejs.org/) installed on your machine.

### Installation

1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install the dependencies:
   ```bash
   npm install
   ```

### Running the App

To start the development server, run:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`. 

## Assumptions and Limitations

- **Backend Dependency**: The frontend is configured to proxy all API requests (starting with `/api`) to `http://localhost:5000`. Therefore, the backend must be running locally on port 5000 for the frontend to fetch or mutate data successfully. If the backend runs on a different port, you must update the proxy target in `vite.config.js`.
- **Styling**: This project uses the new Tailwind CSS v4 (`@tailwindcss/vite`). 
- **State Management**: The app uses standard React local state rather than a global state management library, which is perfectly adequate for a simple TODO application but might require refactoring if the app grows significantly in complexity.
