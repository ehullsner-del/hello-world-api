# Hello World API

A simple RESTful API built with Express.js that provides basic greeting endpoints.

## Features

- Simple Hello World endpoint
- Personalized greetings
- Health check endpoint
- Environment-configurable port

## Installation

```bash
npm install
```

## Usage

Start the server:

```bash
npm start
```

The API will run on `http://localhost:3000` by default. You can configure the port using the `PORT` environment variable:

```bash
PORT=8080 npm start
```

## API Endpoints

### GET /

Returns a Hello World message.

**Response:**
```json
{
  "message": "Hello World!"
}
```

### GET /hello

Returns a Hello World message.

**Response:**
```json
{
  "message": "Hello World!"
}
```

### GET /hello/:name

Returns a personalized greeting.

**Parameters:**
- `name` (string) - The name to greet

**Example:**
```bash
curl http://localhost:3000/hello/Alice
```

**Response:**
```json
{
  "message": "Hello Alice!"
}
```

### GET /health

Returns the API health status and uptime.

**Response:**
```json
{
  "status": "ok",
  "uptime": 42.5
}
```

## Project Structure

```
hello-world-api/
├── index.js           # Main application file
├── package.json       # Project dependencies and scripts
└── README.md          # This file
```

## Technologies

- [Node.js](https://nodejs.org/)
- [Express.js](https://expressjs.com/) v5.2.1

## License

ISC
