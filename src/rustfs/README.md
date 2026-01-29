# 🦀 RustFS Service

A modular Docker Compose configuration system for RustFS S3-compatible object storage with support for multiple environments.

## 🚀 Quick Start

### 1. Build Configurations

Generate all possible configurations using stackbuilder:

```bash
sb build
```

This creates ready-to-use Docker Compose configurations in the `build/` directory.

### 2. Choose Your Configuration

Navigate to the desired configuration:

```bash
# For development with port forwarding
cd build/forwarding/

# For production with Let's Encrypt SSL
cd build/letsencrypt/

# For production with Step CA SSL
cd build/step-ca/

# For devcontainer integration
cd build/devcontainer/
```

### 3. Configure Environment

Copy and edit the environment file:

```bash
cp .env.example .env
# Edit .env with your values
```

### 4. Deploy

Start the services:

```bash
docker compose up --build -d
```

Access:

- S3 API: `http://localhost:9000`
- Web Console: `http://localhost:9001` (for forwarding mode)

## 🔧 Available Configurations

### Environments

- **forwarding**: Development environment with port forwarding (9000/9001)
- **letsencrypt**: Production with Let's Encrypt SSL certificates
- **step-ca**: Production with Step CA SSL certificates
- **devcontainer**: Integration with DevContainer workspace network

### Generated Configurations

Each environment produces a ready-to-deploy configuration:

- `forwarding/` - Development with direct port access
- `letsencrypt/` - Production with Let's Encrypt SSL
- `step-ca/` - Production with Step CA SSL
- `devcontainer/` - DevContainer workspace integration

## 🔧 Environment Variables

### Base Configuration

- `COMPOSE_PROJECT_NAME`: Project name for Docker Compose (default: rustfs)
- `IMAGE`: Docker image (default: rustfs/rustfs:latest)
- `LOG_MAX_SIZE`: Maximum log file size (default: 10m)
- `LOG_MAX_FILE`: Maximum number of log files (default: 3)
- `LOG_COMPRESS`: Enable log compression (default: true)

### RustFS Core

- `RUSTFS_VOLUMES`: Storage volumes path (default: /data/rustfs{0..3})
- `RUSTFS_CONSOLE_ENABLE`: Enable web console (default: true)
- `RUSTFS_ACCESS_KEY`: Access key for S3 API authentication
- `RUSTFS_SECRET_KEY`: Secret key for S3 API authentication

### CORS Configuration

- `RUSTFS_CORS_ALLOWED_ORIGINS`: Allowed CORS origins for S3 API (default: *)
- `RUSTFS_CONSOLE_CORS_ALLOWED_ORIGINS`: Allowed CORS origins for console (default: *)

### Let's Encrypt Configuration

- `VIRTUAL_PORT`: Port for nginx-proxy console routing (default: 9001)
- `VIRTUAL_HOST`: Domain for web console nginx-proxy
- `S3_VIRTUAL_PORT`: Port for nginx-proxy S3 API routing (default: 9000)
- `S3_VIRTUAL_HOST`: Domain for S3 API nginx-proxy
- `LETSENCRYPT_HOST`: Domains for SSL certificate
- `LETSENCRYPT_EMAIL`: Email for certificate registration

### Step CA Configuration

- `VIRTUAL_PORT`: Port for nginx-proxy console routing (default: 9001)
- `VIRTUAL_HOST`: Domain for web console nginx-proxy
- `S3_VIRTUAL_PORT`: Port for nginx-proxy S3 API routing (default: 9000)
- `S3_VIRTUAL_HOST`: Domain for S3 API nginx-proxy
- `LETSENCRYPT_HOST`: Domains for SSL certificate
- `LETSENCRYPT_EMAIL`: Email for certificate registration

## 📦 Using RustFS

### AWS CLI

```bash
# Configure AWS credentials
aws configure set aws_access_key_id YOUR_ACCESS_KEY
aws configure set aws_secret_access_key YOUR_SECRET_KEY

# List buckets
aws --endpoint-url http://localhost:9000 s3 ls

# Create bucket
aws --endpoint-url http://localhost:9000 s3 mb s3://my-bucket

# Upload file
aws --endpoint-url http://localhost:9000 s3 cp file.txt s3://my-bucket/
```

### MinIO Client (mc)

```bash
# Add RustFS alias
mc alias set rustfs http://localhost:9000 YOUR_ACCESS_KEY YOUR_SECRET_KEY

# List buckets
mc ls rustfs

# Create bucket
mc mb rustfs/my-bucket

# Upload file
mc cp file.txt rustfs/my-bucket/
```

### Web Console

Access the web console at `http://localhost:9001` and log in with your `RUSTFS_ACCESS_KEY` and `RUSTFS_SECRET_KEY`.

## 🛠️ Development

### Project Structure

- **`components/`** - Source files used to build final configurations
- **`build/`** - Generated Docker Compose configurations ready to deploy

### Adding New Environments

1. Create directory in `components/environments/` with `docker-compose.yml` and optional `.env.example` file
2. Run `sb build` to generate new combinations

### Modifying Components

1. Edit the component files in `components/`
2. Run `sb build` to regenerate configurations
3. The `build/` directory will be completely recreated

## 🌐 Networks

- **Default**: `rustfs-network` (internal)
- **Let's Encrypt**: `letsencrypt-network` (external)
- **Step CA**: `step-ca-network` (external)
- **DevContainer**: `rustfs-workspace-network` (external)

## 🔒 Security

⚠️ **Production Checklist:**

- Change default access and secret keys
- Use strong passwords for authentication
- Configure firewall rules
- Regular security updates
- Restrict CORS origins in production

## 🆘 Troubleshooting

**Build Issues:**

- Ensure stackbuilder is installed: <https://github.com/zyrakq/stackbuilder>
- Check component file syntax
- Verify all required files exist

**Access Issues:**

- Verify service is running: `docker ps | grep rustfs`
- Review container logs: `docker logs rustfs`
- Check environment variables in `.env` file

**SSL Issues:**

- **Let's Encrypt**: Verify domain DNS and letsencrypt-manager
- **Step CA**: Check step-ca-manager and virtual network config

## 📝 Notes

- The `build/` directory is automatically generated and should not be edited manually
- Environment variables in generated files use `$VARIABLE_NAME` format for proper interpolation
- Each generated configuration includes a complete `docker-compose.yml` and `.env.example`
- Missing `.env.*` files for components are handled gracefully by the build system
