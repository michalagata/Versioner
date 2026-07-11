# Docker Setup for Versioner

This document describes how to set up and use Versioner with Docker.

## Prerequisites

- Docker 20.10+ installed
- Git repository with project files
- At least 2GB free disk space

## Quick Start

### 1. Build Docker Image

```bash
# Build the image
./scripts/_performBuildDocker.sh

# Or with custom name and tag
./scripts/_performBuildDocker.sh -n my-versioner -t v1.0.0
```

### 2. Run Versioner

```bash
# Show help
./scripts/_dockerRun.sh

# Version a project
./scripts/_dockerRun.sh --workspace /path/to/project

# Interactive mode
./scripts/_dockerRun.sh --interactive
```

## Docker Configuration

### Image Details

- **Base Image**: `mcr.microsoft.com/dotnet/aspnet:8.0-alpine`
- **Platform**: `linux/amd64`
- **User**: Non-root (`versioner:1001`)
- **Working Directory**: `/app`
- **Exposed Port**: `8080`

### Volume Mounts

The Docker container expects the following volume mounts:

- `/workspace` - Project directory (read-write)
- `/output` - Output directory (read-write)
- `/app/config` - Configuration files (read-only)

### Environment Variables

- `DOTNET_ENVIRONMENT=Production`
- `LOG_LEVEL=Information`
- `DOTNET_RUNNING_IN_CONTAINER=true`
- `DOTNET_EnableWriteXorExecute=false`

## Usage Examples

### Basic Versioning

```bash
# Version current directory
./scripts/_dockerRun.sh --workspace $(pwd)

# Version specific project with custom config
./scripts/_dockerRun.sh \
  --workspace /path/to/project \
  --config /path/to/config.json \
  --store-version
```

### Background Execution

```bash
# Run in background
./scripts/_dockerRun.sh -d --workspace /path/to/project

# Check container status
docker ps -f name=versioner-container

# View logs
docker logs versioner-container
```

### Interactive Mode

```bash
# Interactive shell
./scripts/_dockerRun.sh --interactive

# Inside container, you can run:
dotnet Versioner.Cli.dll --help
dotnet Versioner.Cli.dll --workingfolder /workspace --storeversionfile
```

## Docker Compose

Use the provided `docker/docker-compose.yml` for easier management:

```bash
# Start services (from project root)
docker-compose -f docker/docker-compose.yml up -d

# View logs
docker-compose -f docker/docker-compose.yml logs -f

# Stop services
docker-compose -f docker/docker-compose.yml down
```

### Compose Configuration

The `docker-compose.yml` file is located in the `docker/` directory:

```yaml
version: '3.8'

services:
  versioner:
    build:
      context: ..
      dockerfile: docker/Dockerfile
      platforms:
        - linux/amd64
    image: versioner:latest
    container_name: versioner
    environment:
      - DOTNET_ENVIRONMENT=Production
      - LOG_LEVEL=Information
    volumes:
      - ../workspace:/workspace:rw
      - ../output:/output:rw
      - ../config:/app/config:ro
      - ../.git:/workspace/.git:ro
    working_dir: /workspace
    command: ["--workingfolder=/workspace"]
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "dotnet", "Versioner.Cli.dll", "--help"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
```

## Registry Deployment

### Build and Push to Registry

```bash
# Build and push to registry
./scripts/_performBuildDocker.sh \
  -r registry.example.com \
  -n versioner \
  -t v1.0.0 \
  --push

# Pull and run from registry
docker pull registry.example.com/versioner:v1.0.0
docker run --rm \
  -v $(pwd):/workspace \
  -v $(pwd)/output:/output \
  registry.example.com/versioner:v1.0.0 \
  --workingfolder=/workspace
```

### Multi-Platform Builds

```bash
# Build for multiple platforms
./scripts/_performBuildDocker.sh -p linux/amd64
./scripts/_performBuildDocker.sh -p linux/arm64

# Create manifest for multi-platform
docker manifest create versioner:latest \
  versioner:linux-amd64 \
  versioner:linux-arm64
docker manifest push versioner:latest
```

## Security Considerations

### Container Security

- **Non-root user**: Container runs as `versioner:1001`
- **Read-only filesystem**: Where possible
- **Minimal base image**: Alpine Linux
- **No unnecessary packages**: Only required dependencies

### Volume Security

- **Workspace**: Read-write access for project files
- **Output**: Read-write access for generated files
- **Config**: Read-only access for configuration
- **Git**: Read-only access for version control

### Network Security

- **No exposed ports**: Unless explicitly configured
- **Internal networking**: Use Docker networks
- **No privileged mode**: Container runs without privileges

## Troubleshooting

### Common Issues

1. **Permission Denied**
   ```bash
   # Fix volume permissions
   sudo chown -R 1001:1001 /path/to/workspace
   ```

2. **Container Won't Start**
   ```bash
   # Check logs
   docker logs versioner-container
   
   # Check image
   docker images versioner
   ```

3. **Volume Mount Issues**
   ```bash
   # Verify mounts
   docker inspect versioner-container | grep -A 10 "Mounts"
   ```

4. **Git Repository Issues**
   ```bash
   # Ensure .git directory is mounted
   docker run --rm \
     -v $(pwd):/workspace \
     -v $(pwd)/.git:/workspace/.git:ro \
     versioner:latest \
     --workingfolder=/workspace
   ```

### Debug Mode

```bash
# Run with debug logging
docker run --rm \
  -e LOG_LEVEL=Debug \
  -v $(pwd):/workspace \
  versioner:latest \
  --workingfolder=/workspace
```

### Health Checks

```bash
# Check container health
docker inspect versioner-container | grep -A 5 "Health"

# Manual health check
docker exec versioner-container dotnet Versioner.Cli.dll --help
```

## Performance Optimization

### Image Size

- **Multi-stage build**: Separate build and runtime stages
- **Alpine base**: Minimal Linux distribution
- **Layer optimization**: Combine RUN commands
- **Cleanup**: Remove build dependencies

### Runtime Performance

- **Volume caching**: Use named volumes for frequently accessed data
- **Resource limits**: Set appropriate memory and CPU limits
- **Health checks**: Monitor container health
- **Restart policies**: Automatic restart on failure

### Build Performance

- **Build cache**: Leverage Docker build cache
- **Parallel builds**: Use buildx for multi-platform
- **Registry mirror**: Use local registry for faster pulls

## Monitoring and Logging

### Container Logs

```bash
# View logs
docker logs versioner-container

# Follow logs
docker logs -f versioner-container

# Logs with timestamps
docker logs -t versioner-container
```

### Resource Monitoring

```bash
# Container stats
docker stats versioner-container

# Detailed information
docker inspect versioner-container
```

### Health Monitoring

```bash
# Health status
docker inspect versioner-container | grep -A 10 "Health"

# Manual health check
curl -f http://localhost:8080/healthz || exit 1
```

## Best Practices

### Development

1. **Use volumes**: Mount source code for development
2. **Environment variables**: Use for configuration
3. **Health checks**: Implement proper health monitoring
4. **Logging**: Use structured logging

### Production

1. **Image tags**: Use specific version tags
2. **Resource limits**: Set appropriate limits
3. **Security**: Run as non-root user
4. **Monitoring**: Implement proper monitoring

### CI/CD

1. **Multi-stage builds**: Separate build and runtime
2. **Cache layers**: Optimize build performance
3. **Security scanning**: Scan images for vulnerabilities
4. **Registry**: Use private registry for production

## Support

For issues and questions:

1. Check the logs: `docker logs versioner-container`
2. Verify configuration: `docker inspect versioner-container`
3. Test with minimal setup: Use `--help` flag
4. Check GitHub issues: [Versioner Issues](https://github.com/anubisworks/Versioner/issues)
