# Design Document: Personalized News

## Overview

Personalized News is a full-stack SaaS web application that aggregates news content from public sources and delivers personalized feeds based on user preferences. The system provides fine-grained control over political bias, category selection, and maintains reading history while enabling social sharing capabilities.

The application follows a modern three-tier architecture with a React-based frontend, Node.js/Express backend, and PostgreSQL database. The design emphasizes security best practices, scalability, and maintainability through clear separation of concerns and modular component design.

Key technical features include:
- JWT-based authentication with bcrypt password hashing
- Scheduled news aggregation with engagement-based ranking
- Real-time bias adjustment and category filtering
- Automated 30-day data retention policies
- OAuth integration for social media sharing
- RESTful API design with comprehensive error handling

## Architecture

### System Architecture

The application follows a client-server architecture with clear separation between presentation, business logic, and data layers:

```mermaid
graph TB
    subgraph "Client Layer"
        UI[React SPA]
    end
    
    subgraph "API Layer"
        API[Express REST API]
        Auth[Auth Middleware]
        RateLimit[Rate Limiter]
    end
    
    subgraph "Service Layer"
        AuthSvc[Authentication Service]
        NewsSvc[News Aggregation Service]
        ProfileSvc[Profile Service]
        HistorySvc[History Service]
        SocialSvc[Social Connector Service]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL)]
        Cache[Redis Cache]
    end
    
    subgraph "External Services"
        NewsAPI[News APIs]
        Bluesky[Bluesky API]
        Mastodon[Mastodon API]
    end
    
    UI -->|HTTPS| API
    API --> Auth
    API --> RateLimit
    API --> AuthSvc
    API --> NewsSvc
    API --> ProfileSvc
    API --> HistorySvc
    API --> SocialSvc
    
    AuthSvc --> DB
    NewsSvc --> DB
    NewsSvc --> Cache
    ProfileSvc --> DB
    HistorySvc --> DB
    SocialSvc --> Bluesky
    SocialSvc --> Mastodon
    
    NewsSvc --> NewsAPI
```

### Technology Stack

**Frontend:**
- React 18+ with functional components and hooks
- React Router for client-side routing
- Axios for HTTP requests
- Tailwind CSS for styling
- Vite for build tooling

**Backend:**
- Node.js 18+ LTS
- Express.js 4.x for REST API
- JWT (jsonwebtoken) for authentication
- bcrypt for password hashing
- node-cron for scheduled tasks
- axios for external API calls

**Database:**
- PostgreSQL 15+ for primary data storage
- Redis for caching news content and session data

**External APIs:**
- NewsAPI.org or similar for news aggregation
- Bluesky AT Protocol API
- Mastodon API (open source alternative)

**Infrastructure:**
- Docker for containerization
- Docker Compose for local development
- Environment-based configuration
- HTTPS/TLS for all communications

### Deployment Architecture

```mermaid
graph LR
    subgraph "Production Environment"
        LB[Load Balancer]
        App1[App Server 1]
        App2[App Server 2]
        DB[(PostgreSQL)]
        Redis[(Redis)]
    end
    
    Client -->|HTTPS| LB
    LB --> App1
    LB --> App2
    App1 --> DB
    App2 --> DB
    App1 --> Redis
    App2 --> Redis
```

## Components and Interfaces

### Frontend Components

**Authentication Components:**
- `LoginForm`: Handles user login with validation
- `RegisterForm`: Manages registration with category selection
- `ProtectedRoute`: HOC for route authentication

**News Feed Components:**
- `NewsFeed`: Main container for personalized news display
- `CategorySection`: Displays headlines for a single category
- `HeadlineCard`: Individual article preview with share button
- `BiasControl`: Slider for political bias adjustment

**Profile Components:**
- `ProfilePage`: User account information display
- `CategoryManager`: Interface for adding/removing categories
- `PasswordChange`: Secure password update form
- `ReadingHistory`: List of recently read articles with delete options

**Social Components:**
- `ShareButton`: Triggers social sharing dialog
- `ShareDialog`: Modal for selecting social network and confirming share

### Backend Services

**Authentication Service (`authService.js`):**
```javascript
class AuthenticationService {
  async register(username, password, categories)
  async login(username, password)
  async validateSession(token)
  async logout(token)
  async changePassword(userId, currentPassword, newPassword)
  validatePasswordComplexity(password)
  hashPassword(password)
  comparePassword(password, hash)
}
```

**News Aggregation Service (`newsService.js`):**
```javascript
class NewsAggregationService {
  async fetchNewsForCategories(categories, biasScale)
  async rankByEngagement(articles)
  async refreshNewsCache()
  async getSourcesByBias(biasScale)
  classifySourceBias(source)
  calculateEngagementScore(article)
}
```

**Profile Service (`profileService.js`):**
```javascript
class ProfileService {
  async getUserProfile(userId)
  async updateCategories(userId, categories)
  async updateBiasScale(userId, biasScale)
  async getCategories()
  validateCategorySelection(categories)
}
```

**History Service (`historyService.js`):**
```javascript
class HistoryService {
  async recordArticleView(userId, articleId, timestamp)
  async getReadingHistory(userId, days = 30)
  async deleteHistoryEntry(userId, entryId)
  async clearAllHistory(userId)
  async cleanupOldEntries()
}
```

**Social Connector Service (`socialService.js`):**
```javascript
class SocialConnectorService {
  async shareToBluesky(userId, articleTitle, articleUrl)
  async shareToMastodon(userId, articleTitle, articleUrl)
  async authenticateSocialNetwork(userId, network, credentials)
  async validateSocialAuth(userId, network)
}
```

### REST API Endpoints

**Authentication Endpoints:**
- `POST /api/auth/register` - Create new user account
- `POST /api/auth/login` - Authenticate user
- `POST /api/auth/logout` - Terminate session
- `GET /api/auth/validate` - Validate current session

**News Endpoints:**
- `GET /api/news/feed` - Get personalized news feed
- `GET /api/news/categories` - List available categories
- `POST /api/news/refresh` - Trigger manual refresh

**Profile Endpoints:**
- `GET /api/profile` - Get user profile
- `PUT /api/profile/categories` - Update category preferences
- `PUT /api/profile/bias` - Update bias scale
- `PUT /api/profile/password` - Change password

**History Endpoints:**
- `POST /api/history/record` - Record article view
- `GET /api/history` - Get reading history
- `DELETE /api/history/:id` - Delete specific entry
- `DELETE /api/history/all` - Clear all history

**Social Endpoints:**
- `POST /api/social/share` - Share article to social network
- `POST /api/social/auth/:network` - Authenticate with social network
- `GET /api/social/status/:network` - Check authentication status

## Data Models

### Database Schema

**users table:**
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  bias_scale INTEGER DEFAULT 50 CHECK (bias_scale IN (0, 25, 50, 75, 100)),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_username ON users(username);
```

**categories table:**
```sql
CREATE TABLE categories (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) UNIQUE NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Pre-populate with 10 categories
INSERT INTO categories (name) VALUES 
  ('Technology'), ('Sports'), ('Politics'), ('Business'), 
  ('Entertainment'), ('Science'), ('Health'), ('World'), 
  ('Environment'), ('Education');
```

**user_categories table:**
```sql
CREATE TABLE user_categories (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  category_id INTEGER REFERENCES categories(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(user_id, category_id)
);

CREATE INDEX idx_user_categories_user ON user_categories(user_id);
```

**news_sources table:**
```sql
CREATE TABLE news_sources (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  url VARCHAR(500) NOT NULL,
  api_endpoint VARCHAR(500),
  bias_classification VARCHAR(20) CHECK (bias_classification IN ('left', 'center', 'right')),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_news_sources_bias ON news_sources(bias_classification);
```

**articles table:**
```sql
CREATE TABLE articles (
  id SERIAL PRIMARY KEY,
  source_id INTEGER REFERENCES news_sources(id),
  category_id INTEGER REFERENCES categories(id),
  title VARCHAR(500) NOT NULL,
  url VARCHAR(1000) UNIQUE NOT NULL,
  summary TEXT,
  engagement_score INTEGER DEFAULT 0,
  published_at TIMESTAMP,
  fetched_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_articles_category ON articles(category_id);
CREATE INDEX idx_articles_engagement ON articles(engagement_score DESC);
CREATE INDEX idx_articles_published ON articles(published_at DESC);
```

**reading_history table:**
```sql
CREATE TABLE reading_history (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  article_id INTEGER REFERENCES articles(id) ON DELETE CASCADE,
  viewed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(user_id, article_id, viewed_at)
);

CREATE INDEX idx_reading_history_user ON reading_history(user_id, viewed_at DESC);
CREATE INDEX idx_reading_history_cleanup ON reading_history(viewed_at);
```

**social_auth table:**
```sql
CREATE TABLE social_auth (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  network VARCHAR(50) NOT NULL CHECK (network IN ('bluesky', 'mastodon')),
  access_token TEXT NOT NULL,
  refresh_token TEXT,
  token_expires_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(user_id, network)
);

CREATE INDEX idx_social_auth_user ON social_auth(user_id);
```

**sessions table:**
```sql
CREATE TABLE sessions (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  token VARCHAR(500) UNIQUE NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sessions_token ON sessions(token);
CREATE INDEX idx_sessions_expires ON sessions(expires_at);
```

### Data Transfer Objects

**User Registration DTO:**
```typescript
interface RegisterRequest {
  username: string;
  password: string;
  selectedCategories: number[];
}

interface RegisterResponse {
  userId: number;
  username: string;
  token: string;
}
```

**Login DTO:**
```typescript
interface LoginRequest {
  username: string;
  password: string;
}

interface LoginResponse {
  userId: number;
  username: string;
  token: string;
  expiresAt: string;
}
```

**News Feed DTO:**
```typescript
interface NewsFeedRequest {
  userId: number;
  biasScale: number;
  categories: number[];
}

interface Article {
  id: number;
  title: string;
  url: string;
  summary: string;
  sourceName: string;
  engagementScore: number;
  publishedAt: string;
}

interface CategoryFeed {
  categoryName: string;
  articles: Article[];
}

interface NewsFeedResponse {
  feeds: CategoryFeed[];
  lastUpdated: string;
}
```

**Profile DTO:**
```typescript
interface UserProfile {
  userId: number;
  username: string;
  biasScale: number;
  selectedCategories: Category[];
  createdAt: string;
}

interface Category {
  id: number;
  name: string;
  description: string;
}
```

**Reading History DTO:**
```typescript
interface HistoryEntry {
  id: number;
  articleTitle: string;
  articleUrl: string;
  viewedAt: string;
}

interface ReadingHistoryResponse {
  entries: HistoryEntry[];
  totalCount: number;
}
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Valid Registration Creates Account

For any valid username and password meeting complexity requirements, submitting registration credentials should result in a new user account being created with a unique user ID.

**Validates: Requirements 1.2**

### Property 2: Password Complexity Enforcement

For any password string that does not contain at least 8 characters with one uppercase letter, one lowercase letter, and one number, the system should reject it during both registration and password change operations.

**Validates: Requirements 1.6, 5.4**

### Property 3: Duplicate Username Prevention

For any existing username in the system, attempting to register a new account with that same username should return an error and prevent account creation.

**Validates: Requirements 1.7**

### Property 4: Category Selection Persistence

For any valid set of one or more category IDs, when a user confirms category selection during registration or profile update, the system should store those preferences and they should be retrievable from the user's profile.

**Validates: Requirements 1.4, 1.5, 5.6**

### Property 5: Authentication Session Creation

For any valid username and password combination that matches a stored user account, submitting login credentials should create an authenticated session with a valid JWT token.

**Validates: Requirements 2.2**

### Property 6: Invalid Credentials Error Handling

For any invalid username or password combination, the authentication system should return a generic error message that does not reveal whether the username or password was incorrect.

**Validates: Requirements 2.3**

### Property 7: Password Hashing

For any user account created in the system, the stored password should be a bcrypt hash and never the plaintext password.

**Validates: Requirements 2.4**

### Property 8: Session Lifecycle Management

For any authenticated session, logging out should invalidate the session token such that subsequent requests using that token are rejected.

**Validates: Requirements 2.6**

### Property 9: Category News Retrieval

For any set of selected categories, the news aggregator should retrieve at least 5 articles for each category from available sources.

**Validates: Requirements 3.2**

### Property 10: Engagement-Based Ranking

For any collection of articles with engagement scores, the ranking function should return articles sorted in descending order by engagement score.

**Validates: Requirements 3.3, 3.4**

### Property 11: Source Failure Resilience

For any news aggregation request where one or more sources fail, the system should log the error and continue retrieving articles from remaining available sources.

**Validates: Requirements 3.7**

### Property 12: Default Bias Scale

For any newly created user account, the bias scale should be initialized to 50%.

**Validates: Requirements 4.2**

### Property 13: Bias-Based Source Distribution

For any bias scale value (0, 25, 50, 75, 100), the news aggregator should retrieve articles from sources whose political bias classification matches the specified distribution (0% = all left, 100% = all right, 50% = equal mix, 25%/75% = proportional mix).

**Validates: Requirements 4.4, 4.5, 4.6, 4.7, 4.9**

### Property 14: Password Change Authentication

For any password change request, the system should require verification of the current password before allowing the new password to be set.

**Validates: Requirements 5.3**

### Property 15: Article View Recording

For any article that a user clicks, the system should create a reading history entry with the article ID, user ID, and timestamp.

**Validates: Requirements 6.1**

### Property 16: Reading History Retention

For any reading history cleanup operation, all entries with timestamps older than 30 days should be deleted, and all entries within 30 days should be retained.

**Validates: Requirements 6.2, 6.3, 6.4**

### Property 17: Reading History Ordering

For any user's reading history query, the returned entries should be sorted in reverse chronological order (most recent first).

**Validates: Requirements 6.5**

### Property 18: Individual History Deletion

For any specific reading history entry ID, the delete operation should remove only that entry and leave all other entries unchanged.

**Validates: Requirements 6.6, 6.8**

### Property 19: Bulk History Deletion

For any user's complete reading history, the delete all operation should remove every entry for that user and leave other users' histories unchanged.

**Validates: Requirements 6.7, 6.8**

### Property 20: Social Network Sharing

For any article with title and URL, when a user confirms sharing to an authenticated social network (Bluesky or Mastodon), the system should successfully post the content to that network.

**Validates: Requirements 7.2, 7.3, 7.5**

### Property 21: Social Authentication Requirement

For any share attempt to a social network where the user has not authenticated, the system should return an authentication required error.

**Validates: Requirements 7.6**

### Property 22: Share Failure Handling

For any share operation that fails due to network or API errors, the system should return an error response that allows retry.

**Validates: Requirements 7.7**

### Property 23: Category Modification

For any user with existing category selections, adding or removing categories should update the user's preferences, with the constraint that at least one category must remain selected.

**Validates: Requirements 8.3, 8.4, 8.5, 8.6**

### Property 24: Minimum Category Enforcement

For any attempt to remove all categories from a user's selections, the system should reject the operation and return an error.

**Validates: Requirements 8.7**

### Property 25: CORS Policy Enforcement

For any HTTP request to the API, the response should include appropriate CORS headers that restrict access to authorized origins.

**Validates: Requirements 9.4**

### Property 26: Rate Limiting

For any client making requests to the API, exceeding the configured rate limit should result in HTTP 429 responses until the rate limit window resets.

**Validates: Requirements 9.5**

### Property 27: Authentication Event Logging

For any login attempt (successful or failed) and any authentication error, the system should create a log entry with timestamp, username, and outcome.

**Validates: Requirements 9.6**

## Error Handling

### Error Categories

**Authentication Errors:**
- `AUTH_001`: Invalid credentials
- `AUTH_002`: Session expired
- `AUTH_003`: Invalid token
- `AUTH_004`: Password complexity requirements not met
- `AUTH_005`: Username already exists
- `AUTH_006`: Current password verification failed

**Validation Errors:**
- `VAL_001`: Missing required fields
- `VAL_002`: Invalid category selection (empty)
- `VAL_003`: Invalid bias scale value
- `VAL_004`: Invalid article ID
- `VAL_005`: Invalid date range

**News Aggregation Errors:**
- `NEWS_001`: No sources available for category
- `NEWS_002`: All sources failed to respond
- `NEWS_003`: Insufficient articles retrieved
- `NEWS_004`: External API rate limit exceeded

**Social Integration Errors:**
- `SOCIAL_001`: Social network authentication required
- `SOCIAL_002`: Social network API error
- `SOCIAL_003`: Invalid social network specified
- `SOCIAL_004`: Token expired or invalid

**Database Errors:**
- `DB_001`: Connection failed
- `DB_002`: Query timeout
- `DB_003`: Constraint violation
- `DB_004`: Record not found

### Error Response Format

All API errors follow a consistent JSON structure:

```json
{
  "error": {
    "code": "AUTH_001",
    "message": "Invalid credentials provided",
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

### Error Handling Strategies

**Retry Logic:**
- External API calls: 3 retries with exponential backoff
- Database operations: 2 retries with 100ms delay
- Social network posts: Manual retry via user action

**Fallback Behavior:**
- If primary news source fails, use cached content (max 2 hours old)
- If all sources fail for a category, display message to user
- If social post fails, save draft for later retry

**Logging:**
- All errors logged with full context (user ID, request parameters, stack trace)
- Authentication failures logged with IP address for security monitoring
- External API failures logged with response codes and headers

**User Communication:**
- Generic messages for security-sensitive errors (authentication)
- Specific actionable messages for user errors (validation)
- Technical details hidden from users, available in logs

## Testing Strategy

### Dual Testing Approach

The application requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples demonstrating correct behavior
- Edge cases and boundary conditions
- Integration points between components
- Error handling scenarios
- UI component rendering

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must be maintained
- Round-trip operations (serialization, encryption)

Together, unit tests catch concrete bugs while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Library Selection:**
- Use `fast-check` for JavaScript/TypeScript property-based testing
- Minimum 100 iterations per property test (due to randomization)
- Each test must reference its design document property via comment tag

**Tag Format:**
```javascript
// Feature: personalized-news, Property 1: Valid Registration Creates Account
```

**Generator Strategy:**
- Create custom generators for domain objects (users, articles, categories)
- Use constraints to generate valid test data
- Include edge cases in generators (empty strings, boundary values, special characters)

### Test Coverage Requirements

**Backend Services (Target: 90% coverage):**
- Authentication Service: All password hashing, validation, session management
- News Aggregation Service: Source selection, ranking, caching
- Profile Service: Category management, bias scale updates
- History Service: Recording, cleanup, deletion
- Social Service: OAuth flow, posting, error handling

**API Endpoints (Target: 100% coverage):**
- All success paths
- All error conditions
- Authentication middleware
- Rate limiting middleware
- CORS configuration

**Frontend Components (Target: 80% coverage):**
- User interactions (clicks, form submissions)
- State management
- Error display
- Loading states

### Testing Tools

**Backend:**
- Jest for unit and integration tests
- fast-check for property-based tests
- Supertest for API endpoint testing
- Mock external APIs (NewsAPI, Bluesky, Mastodon)

**Frontend:**
- Vitest for unit tests
- React Testing Library for component tests
- Mock Service Worker (MSW) for API mocking
- Playwright for end-to-end tests (optional)

**Database:**
- Use test database with migrations
- Reset database state between tests
- Use transactions for test isolation

### Continuous Integration

**Pre-commit:**
- Run linter (ESLint)
- Run formatter (Prettier)
- Run type checker (TypeScript)

**Pull Request:**
- Run all unit tests
- Run all property-based tests
- Check code coverage thresholds
- Run security audit (npm audit)

**Main Branch:**
- Run full test suite
- Deploy to staging environment
- Run smoke tests
- Deploy to production (manual approval)

### Example Property Test

```javascript
// Feature: personalized-news, Property 10: Engagement-Based Ranking
describe('News Aggregation Service', () => {
  it('should rank articles by engagement score in descending order', () => {
    fc.assert(
      fc.property(
        fc.array(articleGenerator(), { minLength: 1, maxLength: 100 }),
        (articles) => {
          const ranked = newsService.rankByEngagement(articles);
          
          // Verify descending order
          for (let i = 0; i < ranked.length - 1; i++) {
            expect(ranked[i].engagementScore)
              .toBeGreaterThanOrEqual(ranked[i + 1].engagementScore);
          }
          
          // Verify same articles (no additions/removals)
          expect(ranked.length).toBe(articles.length);
          expect(new Set(ranked.map(a => a.id)))
            .toEqual(new Set(articles.map(a => a.id)));
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Test Data Management

**Fixtures:**
- 10 predefined categories matching production
- Sample news sources with bias classifications
- Test user accounts with various configurations

**Generators:**
- Random usernames (alphanumeric, 3-50 chars)
- Random passwords (meeting complexity requirements)
- Random articles (with realistic engagement scores)
- Random timestamps (within relevant ranges)

**Cleanup:**
- Automated cleanup of test data after each test
- Separate test database from development database
- Use Docker for isolated test environments

## Implementation Notes

### Security Considerations

**Password Security:**
- Use bcrypt with cost factor 12 for password hashing
- Implement password strength meter in UI
- Consider adding password breach checking (HaveIBeenPwned API)

**Session Management:**
- Use HTTP-only cookies for JWT storage
- Implement CSRF protection
- Rotate session tokens on privilege escalation

**API Security:**
- Implement request signing for sensitive operations
- Add request ID tracking for audit trails
- Use helmet.js for security headers

**Data Privacy:**
- Hash or encrypt sensitive user data
- Implement data retention policies
- Provide data export functionality (GDPR compliance)

### Performance Optimization

**Caching Strategy:**
- Cache news articles in Redis (1-hour TTL)
- Cache user profiles in Redis (5-minute TTL)
- Use ETags for conditional requests

**Database Optimization:**
- Index frequently queried columns
- Use connection pooling
- Implement query result pagination
- Archive old reading history to separate table

**Frontend Optimization:**
- Lazy load components
- Implement virtual scrolling for long lists
- Use React.memo for expensive components
- Optimize bundle size with code splitting

### Scalability Considerations

**Horizontal Scaling:**
- Stateless API servers (session in Redis)
- Load balancer with health checks
- Database read replicas for queries

**Background Jobs:**
- Use Bull queue for async tasks
- Separate worker processes for news aggregation
- Implement job retry logic with exponential backoff

**Monitoring:**
- Application metrics (response times, error rates)
- Database metrics (connection pool, query times)
- External API metrics (success rates, latency)
- User metrics (active users, popular categories)

### Development Workflow

**Stage 1: Authentication and User Management**
- Set up project structure and dependencies
- Implement database schema and migrations
- Build authentication service with bcrypt
- Create registration and login endpoints
- Build basic frontend auth components
- Write unit and property tests for auth

**Stage 2: News Aggregation and Display**
- Integrate with NewsAPI or similar service
- Implement news aggregation service
- Build engagement ranking algorithm
- Create news feed API endpoints
- Build news feed UI components
- Implement caching layer

**Stage 3: Personalization Features**
- Implement category selection during onboarding
- Build category management interface
- Implement bias scale logic
- Create source filtering by bias
- Update news feed to use personalization
- Write property tests for bias distribution

**Stage 4: Reading History and Profile Enhancement**
- Implement history tracking on article clicks
- Build history storage and retrieval
- Create cleanup job for 30-day retention
- Build history viewing UI
- Implement delete operations
- Add profile page enhancements

**Stage 5: Social Integration and Polish**
- Integrate Bluesky AT Protocol
- Integrate Mastodon API
- Build OAuth flow for social networks
- Create share button and dialog UI
- Implement error handling and retry
- Final UI/UX polish and testing

### External API Integration

**NewsAPI Integration:**
```javascript
// Example configuration
const newsApiConfig = {
  apiKey: process.env.NEWS_API_KEY,
  baseUrl: 'https://newsapi.org/v2',
  endpoints: {
    topHeadlines: '/top-headlines',
    everything: '/everything'
  },
  rateLimit: {
    requestsPerDay: 1000,
    requestsPerHour: 100
  }
};
```

**Bluesky Integration:**
```javascript
// Example AT Protocol authentication
const blueskyAuth = {
  service: 'https://bsky.social',
  identifier: user.blueskyHandle,
  password: user.blueskyAppPassword
};
```

**Mastodon Integration:**
```javascript
// Example Mastodon OAuth
const mastodonConfig = {
  instance: user.mastodonInstance,
  clientId: process.env.MASTODON_CLIENT_ID,
  clientSecret: process.env.MASTODON_CLIENT_SECRET,
  redirectUri: `${process.env.APP_URL}/auth/mastodon/callback`
};
```

### Environment Configuration

**Required Environment Variables:**
```bash
# Application
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/personalized_news
REDIS_URL=redis://localhost:6379

# Authentication
JWT_SECRET=your-secret-key-here
JWT_EXPIRY=24h
BCRYPT_ROUNDS=12

# External APIs
NEWS_API_KEY=your-newsapi-key
NEWS_API_BASE_URL=https://newsapi.org/v2

# Social Networks
BLUESKY_SERVICE_URL=https://bsky.social
MASTODON_CLIENT_ID=your-mastodon-client-id
MASTODON_CLIENT_SECRET=your-mastodon-client-secret

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info
LOG_FORMAT=json
```

### Deployment Checklist

- [ ] Environment variables configured
- [ ] Database migrations applied
- [ ] SSL/TLS certificates installed
- [ ] CORS origins configured
- [ ] Rate limiting enabled
- [ ] Logging configured
- [ ] Health check endpoint tested
- [ ] Backup strategy implemented
- [ ] Monitoring alerts configured
- [ ] Documentation updated

