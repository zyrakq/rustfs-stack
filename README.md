# 🚀 RustFS Stack

A comprehensive Docker stack for running RustFS S3-compatible object storage with certificate management solutions.

A lightweight S3-compatible object storage server implementation. Perfect for hosting private object storage with Docker support.

## 🧩 Components

### 🔐 SSL Automation

#### [🔒 Let's Encrypt Manager](src/ssl-automation/letsencrypt-manager)

Automatic SSL certificate management from Let's Encrypt for production deployments. Provides seamless HTTPS integration for Docker containers using nginx-proxy and acme-companion.
[Learn more about Let's Encrypt Manager configuration](src/ssl-automation/letsencrypt-manager/README.md).

#### [🏠 Step CA Manager](src/ssl-automation/step-ca-manager)

Local domain stack with trusted self-signed certificates for virtual network deployments. Includes private CA management and local DNS resolution for development environments.
[Learn more about Step CA Manager configuration](src/ssl-automation/step-ca-manager/README.md).

## 🌐 Services

### 🦀 RustFS

**Location:** [`src/rustfs/`](src/rustfs/)

A modular Docker Compose configuration system for RustFS S3-compatible object storage with support for multiple environments.

## 🎯 Use Cases

- **🌐 Production Deployment**: Use RustFS + Let's Encrypt Manager for public-facing S3-compatible storage
- **🏠 Internal Networks**: Use RustFS + Step CA Manager for private/development environments
- **🔧 Development**: Use RustFS standalone with port forwarding for local development
- **💻 DevContainer**: Use RustFS with devcontainer integration for VS Code remote containers

## 🚀 Quick Start

Each component has its own README with detailed setup instructions. Choose the certificate management solution that fits your deployment scenario.

### RustFS Quick Start

```bash
cd src/rustfs/
sb build
cd build/forwarding/
cp .env.example .env
# Edit .env with your values
docker compose up -d
```

Access:

- S3 API: `http://localhost:9000`
- Web Console: `http://localhost:9001`

## 📄 License

This project is dual-licensed under:

- [Apache License 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)
