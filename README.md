# Personalized News

A SaaS web application that delivers customized news content to users based on their category preferences and political bias settings.

## Project Overview

Personalized News aggregates news from various public sources, ranks content by engagement metrics, and provides users with control over their news consumption experience through:

- Category selection (Technology, Sports, Politics, Business, etc.)
- Political bias adjustment (0-100% scale)
- Reading history management (30-day retention)
- Social sharing capabilities (Bluesky, Mastodon)

## Development Stages

This project is being developed in 5 stages:

1. **Stage 1: Authentication and User Management** - User registration, login, password security, session management
2. **Stage 2: News Aggregation and Display** - News source integration, content retrieval, engagement-based ranking
3. **Stage 3: Personalization Features** - Category management, bias scale implementation, source filtering
4. **Stage 4: Reading History and Profile Enhancement** - History tracking, 30-day retention, profile enhancements
5. **Stage 5: Social Integration and Polish** - Bluesky/Mastodon integration, UI/UX refinements

## Technology Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS
- **Backend**: Node.js, Express, TypeScript
- **Database**: PostgreSQL 15
- **Cache**: Redis 7
- **Authentication**: JWT with bcrypt
- **Testing**: Jest, fast-check (property-based testing)

## Getting Started

See [SETUP.md](SETUP.md) for detailed setup instructions.

## Documentation

- [Requirements Document](.kiro/specs/personalized-news/requirements.md)
- [Design Document](.kiro/specs/personalized-news/design.md)
- [Implementation Tasks](.kiro/specs/personalized-news/tasks.md)

## License

MIT
