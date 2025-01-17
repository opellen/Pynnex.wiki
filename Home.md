# Welcome to PynneX Wiki

PynneX is a pure-Python library for event-driven concurrency with emitter/listener pattern, designed for async and multi-threaded environments.

## 🚀 Quick Navigation

- [Installation Guide](https://github.com/nexconnectio/pynnex#installation)
- [Getting Started](https://github.com/nexconnectio/pynnex#quick-hello-signalsslots)
- [Core Concepts](https://github.com/nexconnectio/pynnex#core-concepts)
- [Contributing Guidelines](https://github.com/nexconnectio/pynnex/blob/main/CONTRIBUTING.md)

## 💡 Why PynneX?

Modern Python applications often blend async I/O and multithreading. PynneX offers a **focused** approach:
- Decorator-based emitters and listeners for clean, event-driven code
- Built-in **thread-safety**, so you don't manually deal with locks or queues
- Easy background task handling via `@nx_with_worker`
- Seamless integration with **asyncio**
- No external dependencies beyond Python 3.10+

## ✨ Key Features

- **Pure Python**: No external dependencies needed
- **Async/Await Friendly**: Supports both synchronous and asynchronous slots
- **Thread-Safe**: Automatic signal/slot management across thread boundaries
- **Worker Thread Pattern**: `@nx_with_worker` for dedicated thread & event loop

## 📚 Documentation

### Basics
- [Installation & Setup](https://github.com/nexconnectio/pynnex#installation)
- [Quick Start Guide](https://github.com/nexconnectio/pynnex#quick-hello-signalsslots)
- [Basic Usage](https://github.com/nexconnectio/pynnex#usage--examples)

### Advanced Topics
- [Thread Safety](https://github.com/nexconnectio/pynnex#thread-safety-and-connection-types)
- [Async Operations](https://github.com/nexconnectio/pynnex#asynchronous-slot-example)
- [Worker Threads](https://github.com/nexconnectio/pynnex#worker-threads)
- [Signal/Slot Patterns](https://github.com/nexconnectio/pynnex#signals-and-slots)

### Development
- [Contributing Guide](https://github.com/nexconnectio/pynnex/blob/main/CONTRIBUTING.md)
- [Testing Guide](https://github.com/nexconnectio/pynnex/blob/main/docs/testing.md)
- [Logging Guidelines](https://github.com/nexconnectio/pynnex/blob/main/docs/logging.md)

## 🤝 Community & Support

- [Issue Tracking](https://github.com/nexconnectio/pynnex/issues)
- [Discussions](https://github.com/nexconnectio/pynnex/discussions)