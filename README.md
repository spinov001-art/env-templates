# .env Templates 🔐

> Copy-paste `.env` templates for common tech stacks. Stop googling environment variable names.

## Available Templates

### FastAPI + PostgreSQL
```env
# .env
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/myapp
SECRET_KEY=change-me-to-random-string
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
CORS_ORIGINS=http://localhost:3000,http://localhost:8080
DEBUG=true
LOG_LEVEL=info
```

### Next.js
```env
# .env.local
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_SITE_URL=http://localhost:3000
DATABASE_URL=postgresql://user:password@localhost:5432/myapp
NEXTAUTH_SECRET=change-me
NEXTAUTH_URL=http://localhost:3000
```

### Django
```env
SECRET_KEY=django-insecure-change-me
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=postgres://user:password@localhost:5432/myapp
REDIS_URL=redis://localhost:6379/0
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your@gmail.com
EMAIL_HOST_PASSWORD=app-password
```

### Node.js + Express
```env
NODE_ENV=development
PORT=3000
DATABASE_URL=mongodb://localhost:27017/myapp
JWT_SECRET=change-me
JWT_EXPIRATION=7d
REDIS_URL=redis://localhost:6379
CORS_ORIGIN=http://localhost:3000
```

### Docker Compose
```env
# .env (used by docker-compose.yml)
POSTGRES_DB=myapp
POSTGRES_USER=user
POSTGRES_PASSWORD=password
PGADMIN_EMAIL=admin@admin.com
PGADMIN_PASSWORD=admin
REDIS_PASSWORD=redis-password
```

### AWS
```env
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_DEFAULT_REGION=us-east-1
S3_BUCKET_NAME=my-bucket
SQS_QUEUE_URL=https://sqs.us-east-1.amazonaws.com/123456789/my-queue
```

### Stripe
```env
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRICE_ID=price_...
```

### Supabase
```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-key
```

### SendGrid / Email
```env
SENDGRID_API_KEY=SG.xxxx
FROM_EMAIL=noreply@yourdomain.com
FROM_NAME=Your App
```

### OpenAI / LLM
```env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o
ANTHROPIC_API_KEY=sk-ant-...
```

## .gitignore Rule

**Always add `.env` to `.gitignore`:**
```
# .gitignore
.env
.env.local
.env.*.local
```

## Best Practices

1. **Never commit `.env` files** — use `.env.example` with placeholder values
2. **Use strong secrets** — `openssl rand -hex 32` for random strings
3. **Separate envs** — `.env.development`, `.env.production`, `.env.test`
4. **Validate on startup** — use pydantic-settings or dotenv to catch missing vars early

## Related

- [Python Project Template](https://github.com/Spinov001/python-project-template)
- [FastAPI Starter Template](https://github.com/Spinov001/fastapi-starter-template)
- [Docker Compose Templates](https://github.com/Spinov001/docker-compose-templates)
- [Awesome Developer Tools 2026](https://github.com/Spinov001/awesome-developer-tools-2026)

## Author

**Alex Spinov** — [GitHub](https://github.com/Spinov001) | [Portfolio](https://github.com/spinov001-art)

⭐ **Repo #200!** Star if useful!


---

## Need a Custom Tool Built?

I build **production-ready scrapers, APIs, and data tools** — 78+ deployed on Apify, 270+ open-source repos.

📧 **[spinov001@gmail.com](mailto:spinov001@gmail.com)** — **$250 flat rate, 48h delivery.** Describe your project, get a free estimate in 2 hours.

🔧 **[Browse 78+ ready-made tools on Apify →](https://apify.com/knotless_cadence)**

