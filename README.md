# BRIGHT Fire Intelligence

## Running the Application

This is a built version of the BRIGHT Fire Intelligence app that connects to a remote backend API.

### Prerequisites

- Node.js installed on your system
- The `http-proxy` npm package

### Setup & Run

1. Install the required dependency:
```bash
npm install http-proxy
```

2. Start the proxy server:
```bash
node proxy-server.js
```

3. Open your browser and navigate to:
```
http://localhost:8000
```

### How It Works

The `proxy-server.js` does two things:
- Serves the static files (HTML, CSS, JS) from the current directory
- Proxies all `/api/*` requests to the backend at `http://15-135-144-167.sslip.io`

This allows the frontend to communicate with the remote backend API while running locally.
