# Collabzz Task Manager Backend

This README provides instructions for setting up and running the backend server for the Collabzz Task Manager project.

## Prerequisites

- [Node.js](https://nodejs.org/) (v14 or higher recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- (Optional) [MongoDB](https://www.mongodb.com/) if using a local database

## Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/your-username/collabzz-task-manager.git
   cd collabzz-task-manager/backend
   ```

2. **Install dependencies:**

   ```bash
   npm install
   # or
   yarn install
   ```

3. **Configure environment variables:**
   - Copy `.env.example` to `.env` and update the values as needed.
   ```bash
   cp .env.example .env
   ```

## Running the Backend

### Development Mode

```bash
npm run dev
# or
yarn dev
```

### Production Mode

```bash
npm run build
npm start
# or
yarn build
yarn start
```

## API Documentation

- The API documentation (if available) can be found at `/api-docs` when the server is running.

## Troubleshooting

- Ensure MongoDB is running if using a local database.
- Check your `.env` configuration for correct values.

## License

This project is licensed under the MIT License.
# Collabzz
