Welcome to the FlyEnv wiki!


## Development Environment Setup Guide
1. Fork the project
2. Clone the repository locally

```bash
git clone <repository-url>
```
3. Install Node.js (Version 20+ recommended)
4. Install Python (Version 3.12+ recommended)
5. Configure Visual Studio Build Tools
* Install Node.js and the "Desktop development with C++" workload.
* Under Individual Components, add:
  * Windows SDK (version matching your target)
  * Spectre-mitigated libraries (required for security hardening)
6. Install node-gyp globally
```bash
npm install -g node-gyp
```
7. Install project dependencies
```bash
npm install
```
8. Launch development mode
```bash
npm run dev
```

Read more in [DEV.md](https://github.com/xpf0000/FlyEnv/blob/master/DEV.md)