# Troubleshooting

## 1. SSCV Dashboard Shows "Backend Offline" Despite Correct Configuration

If you start the UI **before** launching the backend server, the connection will not be available. The backend status check runs only once when the UI initializes, so it may still show "offline" even after the backend becomes available.

**This is not a critical issue** — the SSCV system will still function correctly once the backend is running. To update the status message on the UI without restarting the application:

1. Click the **`Test Connection`** button.
2. This sends a health check request to the backend and displays a popup with the status of FastAPI and Ollama.
3. After closing the popup, the UI message will update to **"Backend connected"** if all services are reachable.

![Backend offline on start](./sscv_docs_images/sscv_app_dashboard_no_backend_onstart.png)

*Figure 1: Initial state – backend offline*

![Test connection clicked](./sscv_docs_images/sscv_app_dashboard_backend_available_test_connection_clicked.png)

*Figure 2: Click "Test Connection" to trigger a health check*

![Backend connected](./sscv_docs_images/sscv_app_dashboard_backend_available_test_connection_clicked_2.png)

*Figure 3: Status updated to "Backend connected"*