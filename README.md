# Python Data Science Docker Environment

A Docker environment with Python 3.11 slim, NumPy 2.0+, and Pandas for data science projects.

## Prerequisites

- Docker
- Docker Compose

## Quick Start

### Using Docker Compose (Recommended)

1. **Build and start the container:**
   ```bash
   docker-compose up -d
   ```

2. **Access the container:**
   ```bash
   docker-compose exec python-numpy bash
   ```

3. **Stop the container:**
   ```bash
   docker-compose down
   ```

### Using Docker directly

1. **Build the image:**
   ```bash
   docker build -t python-pandas-numpy:latest .
   ```

2. **Run the container:**
   ```bash
   docker run -it --rm -v $(pwd):/app python-pandas-numpy:latest bash
   ```

## Project Structure

```
.
├── Dockerfile              # Docker image configuration
├── docker-compose.yml      # Docker Compose configuration
├── requirements.txt        # Python dependencies
├── .dockerignore          # Docker build ignore file
├── .gitignore             # Git ignore file
├── README.md              # This file
└── data/                  # Directory for datasets (created automatically)
```

## Features

- **Python 3.11.13** - Latest stable Python version
- **NumPy 2.3.2** - Latest NumPy 2.x version
- **Pandas 2.3.2** - Latest Pandas version
- **Volume mounting** - Your local files are accessible in the container
- **Data directory** - Dedicated `/app/data` directory for datasets

## Usage Examples

### Interactive Python Session

```bash
# Start container with Docker Compose
docker-compose up -d

# Access Python shell
docker-compose exec python-numpy python

# Or run a Python script
docker-compose exec python-numpy python your_script.py
```

### Running Python Scripts

```bash
# Run a script from your local directory
docker-compose exec python-numpy python /app/your_script.py

# Or mount and run directly
docker run --rm -v $(pwd):/app python-pandas-numpy:latest python /app/your_script.py
```

### Working with Data

```bash
# Place your data files in the data/ directory
mkdir -p data
cp your_dataset.csv data/

# Access data from within the container
docker-compose exec python-numpy python -c "
import pandas as pd
df = pd.read_csv('/app/data/your_dataset.csv')
print(df.head())
"
```

## Development Workflow

1. **Start the environment:**
   ```bash
   docker-compose up -d
   ```

2. **Develop your code** in your local editor (files are synced with the container)

3. **Test your code:**
   ```bash
   docker-compose exec python-numpy python your_script.py
   ```

4. **Stop when done:**
   ```bash
   docker-compose down
   ```

## Environment Variables

The container is configured with the following environment variables:

- `PYTHONPATH=/app` - Adds the app directory to Python path
- `PYTHONDONTWRITEBYTECODE=1` - Prevents Python from writing .pyc files
- `PYTHONUNBUFFERED=1` - Ensures Python output is sent straight to terminal

## Troubleshooting

### Container won't start
```bash
# Check if container is running
docker-compose ps

# View logs
docker-compose logs python-numpy
```

### Permission issues
```bash
# Fix file permissions (if needed)
sudo chown -R $USER:$USER .
```

### Rebuild the image
```bash
# Force rebuild without cache
docker-compose build --no-cache
```

## Customization

### Adding more packages

Edit `requirements.txt` and rebuild:

```bash
# Add your packages to requirements.txt
echo "scikit-learn>=1.3.0" >> requirements.txt

# Rebuild the image
docker-compose build
```

### Changing Python version

Edit the `FROM` line in `Dockerfile`:

```dockerfile
FROM python:3.12-slim  # Change to desired version
```

## Cleanup

```bash
# Remove containers and networks
docker-compose down

# Remove the image
docker rmi python-pandas-numpy:latest

# Remove all unused Docker resources
docker system prune -a
```
