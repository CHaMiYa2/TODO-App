# TODO App - Backend

This is the Express.js backend for the full-stack TODO application, integrated with MongoDB for data persistence.

## Getting Started

Follow these steps to set up and run the backend application:

### Prerequisites
- [Node.js](https://nodejs.org/) installed on your machine.
- A MongoDB cluster (e.g., MongoDB Atlas) or a local MongoDB server.

### Installation

1. Navigate to the **root** directory of the project (one level up from the `backend` folder):
   ```bash
   cd ..
   ```
2. Install the backend dependencies:
   ```bash
   npm install
   ```

### Configuration

Ensure you have a `.env` file located in the **root** directory (not inside the `backend` folder) with the following content:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

### Running the App

To start the server in development mode (using nodemon), run the following command from the **root** directory:
```bash
npm run dev
```

The server will start and run at `http://localhost:5000`.

## MongoDB Connection Notes

- **MongoDB Atlas**: If you are using MongoDB Atlas, make sure you have whitelisted your IP address (or set it to `0.0.0.0/0` to allow access from anywhere) in the Network Access settings.
- **Local MongoDB**: If you want to use a local MongoDB database, change your `MONGO_URI` to `mongodb://localhost:27017/todo-app`.
- **DNS SRV Issues**: If you face an `ECONNREFUSED` error pointing to `_mongodb._tcp.cluster0...` when using an Atlas `mongodb+srv://` string, this is often a local DNS issue with Node.js. A workaround is to replace the `mongodb+srv://` URI in your `.env` with the standard `mongodb://` URI containing the resolved direct node addresses (as currently configured in this project's `.env`).

## Assumptions and Limitations

- **Root Execution**: The backend heavily assumes that `npm run dev` and `npm install` are executed from the **root directory** of the repository (where `package.json` and `.env` are located), even though the source code resides in the `backend/` directory.
- **Environment Loading**: Because the server executes from the root directory, `dotenv.config()` will automatically target the `.env` file in the root.
- **No Auth**: Currently, the backend focuses strictly on TODO CRUD functionality and does not have user authentication or authorization built-in.
