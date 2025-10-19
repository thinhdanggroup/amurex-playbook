# Amurex Docker Playbook

This repository contains Docker Compose configurations to easily set up and run the Amurex backend and frontend applications.

## Quick Start

1. **Copy environment file:**
   ```bash
   cp env.example .env
   # Edit .env with your actual API keys and credentials
   ```

2. **For development with SSL bypass (if you encounter certificate errors):**
   ```bash
   cp env.development.example .env
   # Edit .env with your actual API keys and credentials
   ```

3. **Start the services:**
   ```bash
   docker-compose up --build
   ```

4. **Access the applications:**
   - Frontend: http://localhost:3000
   - Backend: http://localhost:8080

## Common Issues

### SSL Certificate Issues
If you encounter SSL certificate errors like "self-signed certificate in certificate chain" when using brain.amurex.ai, see:

- [SSL Setup Guide](SSL_SETUP_GUIDE.md) - Complete troubleshooting guide
- [SSL Configuration](SSL_CONFIG.md) - Technical implementation details

### CORS Issues
If you encounter CORS errors like "Access-Control-Allow-Origin header contains multiple values", see:

- [CORS Fix Guide](CORS_FIX_GUIDE.md) - Complete CORS configuration guide

### WebSocket Issues
If you encounter WebSocket connection failures or Next.js server binding errors, see:

- [WebSocket Fix Guide](WEBSOCKET_FIX_GUIDE.md) - Complete WebSocket configuration guide

### PostgreSQL Timestamp Issues
If you encounter PostgreSQL timestamp format errors like "invalid input syntax for type timestamp", see:

- [Timestamp Fix Guide](TIMESTAMP_FIX_GUIDE.md) - Complete timestamp formatting guide
- [Timestamp Utility](timestamp_utils.py) - Ready-to-use timestamp conversion functions

## Database Setup

For complete database setup instructions, see [Database Setup Guide](supabase-setup.md).

## Files Included

- `docker-compose.yml` - Main orchestration with Redis
- `docker-compose.online.yml` - Simplified version without Redis  
- `docker-compose.override.yml` - Development overrides
- `Dockerfile.backend` - Python backend container
- `Dockerfile.frontend` - Next.js frontend container
- `env.example` - Environment variables template
- `setup-database.sh` - Interactive database setup helper

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Docker** (version 20.10 or higher)
- **Docker Compose** (version 2.0 or higher)
- **Git** (for cloning the repository)

### Required Services & API Keys

You'll need accounts and API keys for the following services:

#### Required Services

1. **Supabase** - Database and authentication
   - Sign up at [supabase.com](https://supabase.com)
   - Create a new project
   - Get your project URL and API keys

2. **Resend** - Email service
   - Sign up at [resend.com](https://resend.com)
   - Get your API key

3. **AI Services** (at least one required):
   - **OpenAI** - Get API key from [platform.openai.com](https://platform.openai.com)
   - **Groq** - Get API key from [console.groq.com](https://console.groq.com)
   - **Mistral AI** - Get API key from [console.mistral.ai](https://console.mistral.ai)

#### Optional Services

- **Notion Integration** - For document sync
- **Google OAuth** - For Google Docs integration
- **OMI Integration** - For memory integration

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/thinhdanggroup/amurex-playbook.git
cd amurex-playbook
```

### 2. Set Up Supabase Database

⚠️ **IMPORTANT**: Before running the services, you must set up the required database tables in Supabase.

Follow the complete setup guide in [`supabase-setup.md`](./supabase-setup.md) to:
- Create all required database tables
- Set up storage buckets
- Configure Row Level Security (RLS)
- Enable required extensions (like vector for embeddings)

**Quick Helper**: Use the setup script to get guided instructions:

```bash
./setup-database.sh
```

**Common Error**: If you see `"Could not find the table 'public.threads' in the schema cache"`, it means the database tables haven't been created yet. Complete the Supabase setup first.

### 3. Set Up Environment Variables

```bash
# Copy the example environment file
cp env.example .env

# Edit the .env file with your actual values
nano .env  # or use your preferred editor
```

**Important:** You must fill in at least these required variables:

- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `RESEND_API_KEY`
- `OPENAI_API_KEY` (or `GROQ_API_KEY`)
- `MISTRAL_API_KEY`

### 4. Start the Services

```bash
# Start all services
docker compose up -d

# View logs to ensure everything is working
docker compose logs -f
```

### 5. Access the Applications

- **Amurex Web Interface**: <http://localhost:3000>
- **Amurex Backend API**: <http://localhost:8080>
- **Redis**: localhost:6379

## 🔧 Configuration Options

### Using Local AI (Ollama)

To use local AI instead of cloud APIs:

1. Set `CLIENT_MODE=LOCAL` in your `.env` file
2. Start with the local AI profile:

   ```bash
   docker compose --profile local-ai up -d
   ```

3. Pull required models:

   ```bash
   docker exec amurex-ollama ollama pull llama3.2
   ```

### Development Mode

For development with hot reload:

```bash
# Use the development override
docker compose -f docker-compose.yml -f docker-compose.override.yml up -d
```

## 📁 Project Structure

```text
amurex-playbook/
├── docker-compose.yml           # Main orchestration file
├── docker-compose.override.yml  # Development overrides
├── env.example                  # Environment template
├── README.md                    # This file
└── .gitignore                   # Git ignore patterns
```

## 🛠 Troubleshooting

### Common Issues

1. **"Could not find the table 'public.threads' in the schema cache"**:
   - This means the database tables haven't been created yet
   - **Solution**: Follow the complete setup guide in [`supabase-setup.md`](./supabase-setup.md)
   - Create all required tables, functions, and storage buckets in your Supabase project

2. **Services fail to start**: Check that all required environment variables are set

3. **Database connection errors**: Verify your Supabase credentials and database setup

4. **Port conflicts**: Ensure ports 3000, 8080, and 6379 are available

5. **Memory issues**: Ensure Docker has sufficient memory allocated (recommended: 4GB+)

### Useful Commands

```bash
# View service status
docker compose ps

# View logs for specific service
docker compose logs amurex-backend
docker compose logs amurex-web

# Restart a specific service
docker compose restart amurex-backend

# Stop all services
docker compose down

# Remove all data (careful!)
docker compose down -v
```

### Health Checks

All services include health checks. Monitor service health:

```bash
# Check if all services are healthy
docker compose ps

# Services should show "healthy" status
```

## 🔐 Security Considerations

- **Never commit your `.env` file** to version control
- **Use strong, unique passwords** for all services
- **Regularly rotate API keys**
- **Configure Supabase RLS policies** appropriately
- **Use HTTPS in production** with proper SSL certificates

## 📊 Monitoring & Logs

Services are configured with:

- **Health checks** for all components
- **Restart policies** for high availability
- **Volume persistence** for data storage
- **Structured logging** for debugging

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project follows the same license as the original Amurex repositories (AGPL-3.0).

## 🆘 Support

- **Issues**: Create an issue in this repository
- **Discussions**: Join the [Discord community](https://discord.gg/ftUdQsHWbY)
- **Documentation**: Check the individual repo READMEs for detailed API documentation

## 🎯 Next Steps

After successful setup:

1. **Configure integrations**: Set up Notion, Google Docs, or other services
2. **Upload content**: Add your documents for AI-powered search
3. **Install browser extension**: Get the Chrome extension for meeting recording
4. **Explore features**: Try the AI search, meeting summaries, and action items

---

Made with ❤️ by the Amurex Community
