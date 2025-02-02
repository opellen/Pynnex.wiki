# Show HN: FastAPI Realtime Stock Monitor with Python worker threads (Demo Video Included)

I built a real-time stock monitoring demo that simulates market data streams to show how to handle multiple real-time updates in Python—without relying on complex dependencies like Celery.

[Watch the demo video on YouTube](https://www.youtube.com/shorts/SHthW2KCtmM)

## Key concepts:
- Worker threads for background processing
- Event-driven architecture using an emitter-listener pattern
- WebSocket for real-time updates
- Clean separation of concerns

The application leverages **PynneX** (a lightweight Python library) to implement:
1. Signal/slot pattern for event handling
2. Worker thread management
3. Thread-safe task queuing

## Technical stack:
- **FastAPI** as the web framework
- **WebSocket** for real-time communication
- **ag-Grid** for interactive data display
- **eCharts** for candlestick visualization

No message brokers, no task queues, no complex setup—just Python's built-in threading and asyncio combined with a thin event-driven layer.

## Quick start:

```bash
pip install pynnex fastapi python-socketio uvicorn
python examples/fastapi_socketio_stock_monitor.py
```
Then open http://localhost:8000/

[Code](https://github.com/nexconnectio/pynnex/blob/main/examples/fastapi_socketio_stock_monitor.py)
