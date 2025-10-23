# Keycloak with Traefik Reverse Proxy

A production-ready Keycloak deployment with Traefik as a reverse proxy, featuring automatic SSL certificate management via Let's Encrypt.

## 🚀 Features

- **Keycloak 26.3** - Latest stable version with production optimizations
- **Traefik v3.5** - Modern reverse proxy with automatic SSL
- **Let's Encrypt Integration** - Automatic SSL certificate generation and renewal
- **PostgreSQL Support** - External database configuration
- **Production Ready** - Optimized for production deployments
- **Docker Compose** - Easy deployment and management

## 📋 Prerequisites

- Docker and Docker Compose installed
- A domain name pointing to your server
- External PostgreSQL database
- Ports 80 and 443 open on your server

## 🛠️ Quick Setup

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd keycloak-traefik
```

### 2. Configure Environment Variables

```bash
# Copy the example environment file
cp .env.example .env

# Edit the configuration
nano .env
```

Update the following variables in `.env`:

```bash
# Your domain where Keycloak will be accessible
DOMAIN=sso.yourdomain.com

# Keycloak admin credentials
KEYCLOAK_ADMIN=admin
KEYCLOAK_PASSWORD=your-secure-password

# External PostgreSQL database
DB_HOST=your-database-host
DB_PORT=5432
DB_NAME=keycloak
DB_USER=keycloak
DB_PASSWORD=your-database-password
```

### 3. Configure Traefik

Update the email address in `traefik/traefik.yml` for Let's Encrypt:

```yaml
certificatesResolvers:
  letsencrypt:
    acme:
      email: your-email@domain.com  # Update this
      storage: acme.json
      httpChallenge:
        entryPoint: web
```

### 4. Set Proper Permissions

```bash
# Set correct permissions for ACME certificate storage
chmod 600 traefik/acme.json
```

### 5. Deploy

```bash
# Start the services
docker-compose up -d

# Check the logs
docker-compose logs -f
```

## 🌐 Access

- **Keycloak Admin Console**: `https://yourdomain.com/auth/admin`
- **Keycloak Realms**: `https://yourdomain.com/auth/realms/{realm-name}`
- **Traefik Dashboard**: `http://yourdomain.com:8080` (if enabled)

## 📁 Project Structure

```
keycloak-traefik/
├── docker-compose.yml      # Main Docker Compose configuration
├── .env.example           # Environment variables template
├── .gitignore            # Git ignore rules
├── README.md             # This file
└── traefik/
    ├── traefik.yml       # Traefik configuration
    └── acme.json         # SSL certificates storage (auto-generated)
```

## ⚙️ Configuration Details

### Keycloak Configuration

- **Mode**: Production (`start` command)
- **Path**: Accessible under `/auth` subpath
- **Database**: External PostgreSQL
- **Proxy**: Configured for Traefik with proper headers
- **SSL**: Terminated at Traefik level

### Traefik Configuration

- **HTTP**: Port 80 (redirects to HTTPS)
- **HTTPS**: Port 443 with automatic SSL
- **Certificates**: Let's Encrypt with HTTP challenge
- **Docker Integration**: Automatic service discovery

### Security Features

- **SSL/TLS**: Automatic certificate management
- **Proxy Headers**: Proper forwarding for client IP detection
- **Network Isolation**: Services communicate via Docker network
- **Environment Variables**: Sensitive data externalized

## 🔧 Customization

### Adding Custom Themes

Mount your theme directory:

```yaml
volumes:
  - ./themes:/opt/keycloak/themes
```

### Database Configuration

The setup supports external PostgreSQL. Ensure your database:

1. Is accessible from the Docker host
2. Has the specified database and user created
3. Allows connections from your server's IP

### Performance Optimization

After the first successful startup, you can enable optimized mode:

```yaml
command:
  - start
  - --optimized
  - --http-relative-path=/auth
```

## 🐛 Troubleshooting

### Common Issues

1. **Certificate Generation Fails**
   - Ensure domain points to your server
   - Check ports 80/443 are accessible
   - Verify email in traefik.yml

2. **Database Connection Issues**
   - Verify database credentials
   - Check network connectivity
   - Ensure PostgreSQL accepts connections

3. **Keycloak Won't Start**
   - Check Docker logs: `docker-compose logs keycloak`
   - Verify environment variables
   - Ensure database is accessible

### Useful Commands

```bash
# View logs
docker-compose logs -f keycloak
docker-compose logs -f traefik

# Restart services
docker-compose restart

# Update and restart
docker-compose pull
docker-compose up -d

# Check service status
docker-compose ps
```

## 🔒 Security Considerations

1. **Use Strong Passwords**: Generate secure passwords for admin and database
2. **Regular Updates**: Keep Keycloak and Traefik updated
3. **Database Security**: Secure your PostgreSQL instance
4. **Network Security**: Use firewalls and proper network segmentation
5. **Backup Strategy**: Regular backups of database and configuration

## 📝 License

This project is open source. Please check individual component licenses:
- [Keycloak License](https://github.com/keycloak/keycloak/blob/main/LICENSE.txt)
- [Traefik License](https://github.com/traefik/traefik/blob/master/LICENSE.md)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For issues and questions:
1. Check the troubleshooting section
2. Review Keycloak and Traefik documentation
3. Open an issue in this repository

---

**Note**: This setup is designed for production use. For development, consider using `start-dev` mode and simpler configurations.