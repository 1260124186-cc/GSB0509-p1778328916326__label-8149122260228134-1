# Dockerized Weather App (Frontend Only)

A responsive weather application with dynamic backgrounds and a local message board.

## How to Run

1. Open a terminal in this directory.
2. Run the following command:

```bash
docker compose up --build --force-recreate
```

3. Wait for the container to start.

## Services

| Service  | URL | Description |
| :--- | :--- | :--- |
| **Frontend** | http://localhost:3000 | Main User Interface |

## Verification

### 1. Weather Query
1. Open [http://localhost:3000](http://localhost:3000).
2. Enter a city name (e.g., `Beijing`).
3. Click "Search".
   - *Note: This uses a proxy to `wthrcdn.etouch.cn` to bypass CORS.*

### 2. Experience
1. **Dynamic Background**: The background changes based on the weather returned.
2. **Skin Switching**: Toggle between Dark and Light mode.

### 3. Message Board
1. Post a message.
2. Refresh the page.
3. The message should persist (saved in your browser's Local Storage).
