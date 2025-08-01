# demo-service

demo-service

[![Go Version](https://img.shields.io/badge/Go-1.21-blue.svg)](https://golang.org)
[![Gin Framework](https://img.shields.io/badge/Gin-1.9.1-green.svg)](https://gin-gonic.com)
[![Cloud Run](https://img.shields.io/badge/Google%20Cloud-Run-blue.svg)](https://cloud.google.com/run)

## 🚀 Quick Start

### Prerequisites

- Go 1.21 or later
- Docker (optional, for containerization)
- Google Cloud SDK (for deployment)

### Local Development

1. **Clone the repository:**
```bash
git clone https://github.com/tech-day-2025/demo-service.git
cd demo-service
```

2. **Install dependencies:**
```bash
go mod download
```

3. **Create a `.env` file (optional):**
```env
GIN_MODE=debug
PORT=8080
```

4. **Run the service:**
```bash
go run main.go
```

The service will be available at `http://localhost:8080`

### 🛠️ API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Welcome message |
| GET | `/health` | Health check |
| GET | `/api/v1/status` | Service status |
| GET | `/api/v1/example` | Example endpoint |

### 🐳 Docker

**Build and run with Docker:**

```bash
# Build image
docker build -t demo-service .

# Run container
docker run -p 8080:8080 demo-service
```

### 🧪 Testing

**Run tests:**
```bash
go test -v ./...
```

**Run with coverage:**
```bash
go test -v -cover ./...
```

**Check code formatting:**
```bash
go fmt ./...
go vet ./...
```

## 🚀 Deployment

This service is configured to automatically deploy to Google Cloud Run when code is pushed to the `develop` branch.

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | `8080` |
| `GIN_MODE` | Gin mode (debug/release) | `release` |

### Google Cloud Configuration

- **Project:** `solution-architect-lab`
- **Region:** `asia-southeast1`
- **Service Name:** `demo-service`

### Development Workflow

1. **Create a feature branch** from `main`
2. **Make your changes** and commit them
3. **Push to your feature branch**
4. **Create a Pull Request** to `develop`
5. **After review and merge**, the service will automatically deploy to Cloud Run

## 🏗️ Project Structure

```
demo-service/
├── main.go              # Main application file
├── main_test.go         # Unit tests
├── go.mod               # Go module file
├── go.sum               # Go dependencies
├── Dockerfile           # Docker configuration
├── .github/
│   └── workflows/
│       └── deploy.yml   # CI/CD pipeline
├── .gitignore           # Git ignore rules
├── README.md            # This file
└── catalog-info.yaml    # Backstage catalog info
```

## 🛡️ Security

- CORS enabled for cross-origin requests
- Health checks for monitoring
- Container runs as non-root user
- Environment-based configuration

## 📈 Monitoring

The service includes:
- Health check endpoint (`/health`)
- Status endpoint (`/api/v1/status`)
- Structured logging
- Metrics ready (add your preferred metrics library)

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 🔗 Links

- [GitHub Repository](https://github.com/tech-day-2025/demo-service)
- [GitHub Actions](https://github.com/tech-day-2025/demo-service/actions)
- [Google Cloud Console](https://console.cloud.google.com/run?project=solution-architect-lab)

---

Generated with ❤️ using [Backstage](https://backstage.io)
