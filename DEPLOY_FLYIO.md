# Fly.io Deployment Guide

## Prerequisites

1. **Install Fly CLI**
   ```bash
   curl -L https://fly.io/install.sh | sh
   ```

2. **Create a Fly.io Account**
   - Visit https://fly.io and sign up
   - Authenticate with CLI:
   ```bash
   fly auth login
   ```

## Setup PostgreSQL Database on Fly.io

### Option 1: Create a Managed PostgreSQL Database

```bash
# Launch a PostgreSQL database in the same region
fly postgres create \
  --name b2c-db \
  --region lhr \
  --initial-cluster-size 1 \
  --vm-size shared-cpu-1x

# Attach the database to your app (after creating the app)
fly postgres attach b2c-db --app b2c-ecommerce-api
```

### Option 2: Use External Database

If using an external database provider (AWS RDS, DigitalOcean, etc.):
- Set the connection string as a secret in the next step

## Deploy Application

### 1. Prepare the Application

```bash
# Clone the repository
git clone https://github.com/code-keep-test-org/b2c-ecommerce-api-old.git
cd b2c-ecommerce-api-old

# Make sure fly.toml is in the root directory (already added)
```

### 2. Launch on Fly.io

```bash
# Launch the app (interactive setup)
fly launch --name b2c-ecommerce-api --region lhr

# Or if you already have fly.toml configured:
fly deploy
```

### 3. Set Environment Secrets

```bash
# Set database credentials as secrets
fly secrets set \
  DB_HOST=your-db-host.internal \
  DB_PORT=5432 \
  DB_USER=ecommerce \
  DB_PASSWORD=your_secure_password \
  DB_NAME=b2c_ecommerce \
  JWT_SECRET=your_jwt_secret_key_here

# For external databases, set the full connection string:
fly secrets set DATABASE_URL=postgres://user:pass@host:port/dbname
```

### 4. Verify Deployment

```bash
# Check status
fly status

# View logs
fly logs

# Access your app
fly open
```

## Scaling Configuration

### Horizontal Scaling (Multiple Instances)

```bash
# Scale to 2 machines
fly scale count 2

# View current scale
fly scale show
```

### Vertical Scaling (More Resources)

```bash
# Increase VM size
fly scale vm shared-cpu-2x

# Available options:
# - shared-cpu-1x (1 vCPU, 256MB RAM)
# - shared-cpu-2x (2 vCPU, 512MB RAM)
# - dedicated-cpu-1x (1 vCPU, 2GB RAM)
# - dedicated-cpu-2x (2 vCPU, 4GB RAM)
```

## Monitoring & Logs

```bash
# Real-time logs
fly logs --follow

# View metrics
fly metrics

# Check machine status
fly machines list
```

## Environment Variables

To add or update environment variables:

```bash
# Set environment variables (non-sensitive)
fly config set env ENV=production

# Or edit fly.toml and redeploy
fly deploy
```

## Database Migrations

If you need to run migrations:

```bash
# SSH into the machine
fly ssh console

# Run migrations inside the machine
./main migrate

# Exit
exit
```

## Continuous Deployment (Optional)

### GitHub Actions Integration

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Fly

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

Then add your Fly API token to GitHub Secrets:
1. Go to https://web.fly.io/user/personal_access_tokens
2. Create a new token
3. Add it to GitHub repo secrets as `FLY_API_TOKEN`

## Troubleshooting

### Check app status
```bash
fly status -a b2c-ecommerce-api
```

### View recent deployments
```bash
fly history -a b2c-ecommerce-api
```

### Rollback to previous version
```bash
fly releases -a b2c-ecommerce-api
fly rollback <release_id> -a b2c-ecommerce-api
```

### Common Issues

**Port binding error**: Ensure your app listens on `0.0.0.0:8080`

**Database connection timeout**: 
- Check if database is in the same region
- Verify secrets are set correctly with `fly secrets list`

**Health check failing**:
- Implement a `/health` endpoint in your app
- Or disable health checks in `fly.toml` temporarily for debugging

## Production Best Practices

1. **Use strong passwords** for database credentials
2. **Enable backups** for PostgreSQL database
3. **Set up monitoring** with Sentry or similar
4. **Configure auto-scaling** based on CPU/memory
5. **Use CDN** for static assets
6. **Enable rate limiting** in your API
7. **Monitor logs** regularly for errors

## Regional Deployment

Change region in `fly.toml`:
```toml
primary_region = "sjc"  # San Jose
# or
primary_region = "iad"  # Northern Virginia
# or
primary_region = "dfw"  # Dallas
# or
primary_region = "lhr"  # London
```

Full list: https://fly.io/docs/reference/regions/
