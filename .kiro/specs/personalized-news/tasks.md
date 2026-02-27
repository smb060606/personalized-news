# Implementation Plan: Personalized News

## Overview

This implementation plan breaks down the Personalized News application into 5 development stages, following the architecture defined in the design document. Each stage builds incrementally on previous work, with property-based tests integrated throughout to validate correctness properties. The application uses React/Vite for the frontend, Node.js/Express for the backend, PostgreSQL for data storage, and Redis for caching.

## Tasks

### Stage 1: Authentication and User Management

- [x] 1. Set up project structure and dependencies
  - Create monorepo structure with frontend and backend directories
  - Initialize React app with Vite and Tailwind CSS
  - Initialize Node.js/Express backend with TypeScript support
  - Set up Docker Compose for PostgreSQL and Redis
  - Create environment configuration templates
  - _Requirements: 9.1, 9.8, 10.1, 10.6_

- [x] 2. Implement database schema and migrations
  - [x] 2.1 Create database migration system
    - Set up migration tool (node-pg-migrate or similar)
    - Create initial migration for users table
    - Create migration for categories table with 10 predefined categories
    - Create migration for user_categories junction table
    - Create migration for sessions table
    - _Requirements: 9.2, 1.3_
  
  - [x] 2.2 Create database connection module
    - Implement PostgreSQL connection pool
    - Add connection health check
    - Implement error handling and retry logic
    - _Requirements: 9.2_

- [x] 3. Implement Authentication Service
  - [x] 3.1 Build password security functions
    - Implement bcrypt password hashing with cost factor 12
    - Create password complexity validation function
    - Create password comparison function
    - _Requirements: 1.6, 2.4_
  
  - [x] 3.2 Write property test for password complexity
    - **Property 2: Password Complexity Enforcement**
    - **Validates: Requirements 1.6, 5.4**
  
  - [x] 3.3 Write property test for password hashing
    - **Property 7: Password Hashing**
    - **Validates: Requirements 2.4**
  
  - [x] 3.4 Implement user registration logic
    - Create register function with username/password validation
    - Implement duplicate username check
    - Store user with hashed password and default bias scale (50%)
    - _Requirements: 1.1, 1.2, 1.6, 1.7, 4.2_
  
  - [x] 3.5 Write property tests for registration
    - **Property 1: Valid Registration Creates Account**
    - **Validates: Requirements 1.2**
    - **Property 3: Duplicate Username Prevention**
    - **Validates: Requirements 1.7**
    - **Property 12: Default Bias Scale**
    - **Validates: Requirements 4.2**
  
  - [x] 3.6 Implement user login logic
    - Create login function with credential validation
    - Generate JWT tokens with 24-hour expiry
    - Store session in database
    - Implement generic error messages for security
    - _Requirements: 2.1, 2.2, 2.3_
  
  - [ ]* 3.7 Write property tests for authentication
    - **Property 5: Authentication Session Creation**
    - **Validates: Requirements 2.2**
    - **Property 6: Invalid Credentials Error Handling**
    - **Validates: Requirements 2.3**
  
  - [x] 3.8 Implement session management
    - Create session validation middleware
    - Implement logout function to invalidate tokens
    - Add session cleanup for expired tokens
    - _Requirements: 2.5, 2.6_
  
  - [ ]* 3.9 Write property test for session lifecycle
    - **Property 8: Session Lifecycle Management**
    - **Validates: Requirements 2.6**
    - **Property 27: Authentication Event Logging**
    - **Validates: Requirements 9.6**

- [x] 4. Create authentication API endpoints
  - [x] 4.1 Implement POST /api/auth/register endpoint
    - Accept username, password, and selectedCategories
    - Validate input and create user account
    - Store user category preferences
    - Return JWT token and user info
    - _Requirements: 1.1, 1.2, 1.4, 1.5_
  
  - [x] 4.2 Write property test for category persistence
    - **Property 4: Category Selection Persistence**
    - **Validates: Requirements 1.4, 1.5, 5.6**
  
  - [x] 4.3 Implement POST /api/auth/login endpoint
    - Accept username and password
    - Validate credentials and create session
    - Return JWT token with expiry
    - _Requirements: 2.1, 2.2_
  
  - [x] 4.4 Implement POST /api/auth/logout endpoint
    - Validate JWT token
    - Invalidate session in database
    - Return success confirmation
    - _Requirements: 2.6_
  
  - [x] 4.5 Implement GET /api/auth/validate endpoint
    - Validate JWT token from request header
    - Return user info if valid
    - _Requirements: 2.2_
  
  - [x] 4.6 Add authentication middleware
    - Create JWT validation middleware
    - Implement rate limiting middleware
    - Add CORS configuration
    - Add request logging
    - _Requirements: 9.4, 9.5, 9.6_
  
  - [x]* 4.7 Write property tests for API security
    - **Property 25: CORS Policy Enforcement**
    - **Validates: Requirements 9.4**
    - **Property 26: Rate Limiting**
    - **Validates: Requirements 9.5**

- [x] 5. Build frontend authentication components
  - [x] 5.1 Create RegisterForm component
    - Build form with username and password fields
    - Add password complexity validation with visual feedback
    - Display 10 category checkboxes for selection
    - Implement form submission with error handling
    - _Requirements: 1.1, 1.3, 1.4, 1.6_
  
  - [x] 5.2 Create LoginForm component
    - Build form with username and password fields
    - Implement form submission with error handling
    - Store JWT token in HTTP-only cookie or localStorage
    - Redirect to news feed on success
    - _Requirements: 2.1, 2.2_
  
  - [x] 5.3 Create ProtectedRoute component
    - Implement route guard with JWT validation
    - Redirect to login if not authenticated
    - Handle token expiry gracefully
    - _Requirements: 2.2, 2.5_
  
  - [x] 5.4 Set up React Router
    - Configure routes for login, register, and protected pages
    - Implement navigation components
    - _Requirements: 9.1_

- [x] 6. Checkpoint - Stage 1 Complete
  - Ensure all tests pass, ask the user if questions arise.

### Stage 2: News Aggregation and Display

- [ ] 7. Set up external news API integration
  - [ ] 7.1 Create news source configuration
    - Set up NewsAPI.org or similar service credentials
    - Create news_sources table seed data with bias classifications
    - Define source-to-category mappings
    - _Requirements: 3.1, 4.8_
  
  - [ ] 7.2 Implement external API client
    - Create HTTP client for news API with retry logic
    - Implement rate limiting awareness
    - Add response caching
    - Handle API errors gracefully
    - _Requirements: 3.1, 3.7_
  
  - [ ] 7.3 Write property test for source failure resilience
    - **Property 11: Source Failure Resilience**
    - **Validates: Requirements 3.7**

- [ ] 8. Implement News Aggregation Service
  - [ ] 8.1 Create article fetching logic
    - Implement fetchNewsForCategories function
    - Retrieve at least 5 articles per category
    - Store articles in database with engagement scores
    - Handle source failures with fallback
    - _Requirements: 3.1, 3.2_
  
  - [ ]* 8.2 Write property test for category news retrieval
    - **Property 9: Category News Retrieval**
    - **Validates: Requirements 3.2**
  
  - [ ] 8.3 Implement engagement-based ranking
    - Create calculateEngagementScore function
    - Implement rankByEngagement function with sorting
    - Return top 5 articles per category
    - _Requirements: 3.3, 3.4_
  
  - [ ]* 8.4 Write property test for engagement ranking
    - **Property 10: Engagement-Based Ranking**
    - **Validates: Requirements 3.3, 3.4**
  
  - [ ] 8.5 Implement Redis caching layer
    - Cache fetched articles with 1-hour TTL
    - Implement cache invalidation on refresh
    - Add fallback to cached data if sources fail
    - _Requirements: 3.6_
  
  - [ ] 8.6 Create scheduled news refresh job
    - Set up node-cron for hourly refresh
    - Implement background job to fetch and cache news
    - Add job monitoring and error logging
    - _Requirements: 3.6_

- [ ] 9. Create news API endpoints
  - [ ] 9.1 Implement GET /api/news/feed endpoint
    - Accept user authentication token
    - Retrieve user's selected categories
    - Fetch personalized news feed
    - Return categorized articles with engagement scores
    - _Requirements: 3.2, 3.3, 3.4_
  
  - [ ] 9.2 Implement GET /api/news/categories endpoint
    - Return list of all 10 available categories
    - Include category IDs and descriptions
    - _Requirements: 1.3, 8.2_
  
  - [ ] 9.3 Implement POST /api/news/refresh endpoint
    - Trigger manual news refresh for user
    - Invalidate cache and fetch fresh content
    - Return updated feed
    - _Requirements: 3.6_

- [ ] 10. Build frontend news feed components
  - [ ] 10.1 Create NewsFeed container component
    - Fetch news feed data on mount
    - Handle loading and error states
    - Implement auto-refresh every hour
    - Display categories with articles
    - _Requirements: 3.2, 3.4, 3.6_
  
  - [ ] 10.2 Create CategorySection component
    - Display category name as header
    - Render top 5 articles for category
    - Show empty state if no articles
    - _Requirements: 3.4_
  
  - [ ] 10.3 Create HeadlineCard component
    - Display article title and summary
    - Show source name and engagement score
    - Implement click handler to open article in new tab
    - Add share button placeholder
    - _Requirements: 3.5, 7.1_
  
  - [ ] 10.4 Style news feed with Tailwind CSS
    - Create responsive grid layout
    - Style cards with hover effects
    - Add loading skeletons
    - Implement mobile-friendly design
    - _Requirements: 9.1_

- [ ] 11. Checkpoint - Stage 2 Complete
  - Ensure all tests pass, ask the user if questions arise.

### Stage 3: Personalization Features

- [ ] 12. Implement bias scale logic
  - [ ] 12.1 Create source filtering by bias
    - Implement getSourcesByBias function
    - Calculate source distribution based on bias scale (0, 25, 50, 75, 100)
    - Filter sources by political classification (left/center/right)
    - _Requirements: 4.1, 4.4, 4.5, 4.6, 4.7_
  
  - [ ]* 12.2 Write property test for bias distribution
    - **Property 13: Bias-Based Source Distribution**
    - **Validates: Requirements 4.4, 4.5, 4.6, 4.7, 4.9**
  
  - [ ] 12.3 Update news aggregation to use bias filtering
    - Modify fetchNewsForCategories to accept biasScale parameter
    - Apply source filtering before fetching articles
    - Ensure same stories from different sources based on bias
    - Update within 5 seconds of bias change
    - _Requirements: 4.3, 4.9_

- [ ] 13. Create Profile Service
  - [ ] 13.1 Implement profile retrieval
    - Create getUserProfile function
    - Fetch user info, categories, and bias scale
    - _Requirements: 5.1, 5.7_
  
  - [ ] 13.2 Implement category management
    - Create updateCategories function
    - Validate at least one category selected
    - Update user_categories table
    - _Requirements: 5.6, 8.3, 8.4, 8.5_
  
  - [ ]* 13.3 Write property tests for category management
    - **Property 23: Category Modification**
    - **Validates: Requirements 8.3, 8.4, 8.5, 8.6**
    - **Property 24: Minimum Category Enforcement**
    - **Validates: Requirements 8.7**
  
  - [ ] 13.4 Implement bias scale update
    - Create updateBiasScale function
    - Validate bias scale value (0, 25, 50, 75, 100)
    - Update user record
    - _Requirements: 4.1, 5.7_
  
  - [ ] 13.5 Implement password change
    - Create changePassword function
    - Verify current password before update
    - Validate new password complexity
    - Hash and store new password
    - _Requirements: 5.2, 5.3, 5.4, 5.5_
  
  - [ ]* 13.6 Write property test for password change
    - **Property 14: Password Change Authentication**
    - **Validates: Requirements 5.3**

- [ ] 14. Create profile API endpoints
  - [ ] 14.1 Implement GET /api/profile endpoint
    - Return user profile with categories and bias scale
    - _Requirements: 5.1, 5.7_
  
  - [ ] 14.2 Implement PUT /api/profile/categories endpoint
    - Accept array of category IDs
    - Validate and update user categories
    - Trigger news feed refresh
    - _Requirements: 5.6, 8.3, 8.6_
  
  - [ ] 14.3 Implement PUT /api/profile/bias endpoint
    - Accept bias scale value
    - Validate and update user bias setting
    - Trigger news feed refresh
    - _Requirements: 4.1, 4.3, 5.7_
  
  - [ ] 14.4 Implement PUT /api/profile/password endpoint
    - Accept current and new passwords
    - Validate and update password
    - Return confirmation
    - _Requirements: 5.2, 5.3, 5.4, 5.5_

- [ ] 15. Build frontend profile and personalization components
  - [ ] 15.1 Create ProfilePage component
    - Display username and account creation date
    - Show current bias scale setting
    - Link to category management
    - Link to password change
    - _Requirements: 5.1, 5.7_
  
  - [ ] 15.2 Create BiasControl component
    - Build slider with 5 positions (0, 25, 50, 75, 100)
    - Display labels (Left, Center-Left, Center, Center-Right, Right)
    - Implement onChange handler with API call
    - Show loading state during update
    - _Requirements: 4.1, 4.3_
  
  - [ ] 15.3 Create CategoryManager component
    - Display all 10 categories with checkboxes
    - Show currently selected categories
    - Implement add/remove with validation
    - Prevent deselecting all categories
    - Update news feed on change
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.7_
  
  - [ ] 15.4 Create PasswordChange component
    - Build form with current and new password fields
    - Add password complexity validation
    - Implement form submission with error handling
    - Show success confirmation
    - _Requirements: 5.2, 5.3, 5.4, 5.5_
  
  - [ ] 15.5 Integrate BiasControl into NewsFeed
    - Add bias slider to news feed header
    - Update feed when bias changes
    - Show loading indicator during refresh
    - _Requirements: 4.1, 4.3_

- [ ] 16. Checkpoint - Stage 3 Complete
  - Ensure all tests pass, ask the user if questions arise.

### Stage 4: Reading History and Profile Enhancement

- [ ] 17. Implement History Service
  - [ ] 17.1 Create article view recording
    - Implement recordArticleView function
    - Store user_id, article_id, and timestamp
    - Handle duplicate views gracefully
    - _Requirements: 6.1_
  
  - [ ]* 17.2 Write property test for view recording
    - **Property 15: Article View Recording**
    - **Validates: Requirements 6.1**
  
  - [ ] 17.3 Implement reading history retrieval
    - Create getReadingHistory function
    - Filter entries from last 30 days
    - Sort in reverse chronological order
    - Include article details (title, URL)
    - _Requirements: 6.2, 6.4, 6.5_
  
  - [ ]* 17.4 Write property test for history ordering
    - **Property 17: Reading History Ordering**
    - **Validates: Requirements 6.5**
  
  - [ ] 17.5 Implement history deletion
    - Create deleteHistoryEntry function for individual entries
    - Create clearAllHistory function for bulk deletion
    - Ensure user isolation (only delete own history)
    - _Requirements: 6.6, 6.7, 6.8_
  
  - [ ]* 17.6 Write property tests for history deletion
    - **Property 18: Individual History Deletion**
    - **Validates: Requirements 6.6, 6.8**
    - **Property 19: Bulk History Deletion**
    - **Validates: Requirements 6.7, 6.8**
  
  - [ ] 17.7 Create automated cleanup job
    - Implement cleanupOldEntries function
    - Delete entries older than 30 days
    - Schedule daily cleanup with node-cron
    - _Requirements: 6.2, 6.3_
  
  - [ ]* 17.8 Write property test for retention policy
    - **Property 16: Reading History Retention**
    - **Validates: Requirements 6.2, 6.3, 6.4**

- [ ] 18. Create history API endpoints
  - [ ] 18.1 Implement POST /api/history/record endpoint
    - Accept article ID from authenticated user
    - Record view with timestamp
    - Return success confirmation
    - _Requirements: 6.1_
  
  - [ ] 18.2 Implement GET /api/history endpoint
    - Return user's reading history from last 30 days
    - Include article details and timestamps
    - Sort in reverse chronological order
    - _Requirements: 6.4, 6.5_
  
  - [ ] 18.3 Implement DELETE /api/history/:id endpoint
    - Delete specific history entry
    - Validate user owns the entry
    - Return confirmation
    - _Requirements: 6.6, 6.8_
  
  - [ ] 18.4 Implement DELETE /api/history/all endpoint
    - Clear all history for authenticated user
    - Return confirmation with count deleted
    - _Requirements: 6.7, 6.8_

- [ ] 19. Build frontend reading history components
  - [ ] 19.1 Update HeadlineCard to track views
    - Add onClick handler to record article view
    - Call POST /api/history/record when article clicked
    - Open article in new tab
    - _Requirements: 3.5, 6.1_
  
  - [ ] 19.2 Create ReadingHistory component
    - Fetch and display reading history
    - Show article title, URL, and timestamp
    - Format timestamps as relative time (e.g., "2 hours ago")
    - Display in reverse chronological order
    - _Requirements: 6.4, 6.5_
  
  - [ ] 19.3 Add history deletion controls
    - Add delete button for each history entry
    - Add "Clear All" button with confirmation dialog
    - Show success message after deletion
    - Refresh list after deletion
    - _Requirements: 6.6, 6.7, 6.8_
  
  - [ ] 19.4 Integrate ReadingHistory into ProfilePage
    - Add reading history section to profile
    - Show entry count
    - Link to full history page if needed
    - _Requirements: 6.4_

- [ ] 20. Checkpoint - Stage 4 Complete
  - Ensure all tests pass, ask the user if questions arise.

### Stage 5: Social Integration and Polish

- [ ] 21. Set up social network integrations
  - [ ] 21.1 Create social_auth table migration
    - Add migration for social authentication tokens
    - _Requirements: 7.2, 7.3_
  
  - [ ] 21.2 Implement Bluesky AT Protocol integration
    - Set up Bluesky API client
    - Implement OAuth authentication flow
    - Create post creation function
    - Handle authentication errors
    - _Requirements: 7.2, 7.4, 7.6_
  
  - [ ] 21.3 Implement Mastodon API integration
    - Set up Mastodon API client
    - Implement OAuth authentication flow
    - Create post creation function
    - Handle authentication errors
    - _Requirements: 7.3, 7.4, 7.6_

- [ ] 22. Implement Social Connector Service
  - [ ] 22.1 Create social authentication functions
    - Implement authenticateSocialNetwork function
    - Store OAuth tokens securely
    - Implement token refresh logic
    - _Requirements: 7.6_
  
  - [ ]* 22.2 Write property test for social auth requirement
    - **Property 21: Social Authentication Requirement**
    - **Validates: Requirements 7.6**
  
  - [ ] 22.3 Create social sharing functions
    - Implement shareToBluesky function
    - Implement shareToMastodon function
    - Format article title and URL for posting
    - Complete within 3 seconds
    - _Requirements: 7.4, 7.5_
  
  - [ ]* 22.4 Write property tests for social sharing
    - **Property 20: Social Network Sharing**
    - **Validates: Requirements 7.2, 7.3, 7.5**
    - **Property 22: Share Failure Handling**
    - **Validates: Requirements 7.7**

- [ ] 23. Create social API endpoints
  - [ ] 23.1 Implement POST /api/social/auth/:network endpoint
    - Accept network name (bluesky or mastodon)
    - Handle OAuth callback
    - Store authentication tokens
    - Return success confirmation
    - _Requirements: 7.6_
  
  - [ ] 23.2 Implement GET /api/social/status/:network endpoint
    - Check if user is authenticated with network
    - Return authentication status
    - _Requirements: 7.6_
  
  - [ ] 23.3 Implement POST /api/social/share endpoint
    - Accept network, article title, and URL
    - Validate user authentication
    - Post to selected network
    - Handle errors with retry option
    - _Requirements: 7.1, 7.4, 7.5, 7.7_

- [ ] 24. Build frontend social sharing components
  - [ ] 24.1 Create ShareButton component
    - Add share icon to HeadlineCard
    - Open ShareDialog on click
    - Pass article title and URL
    - _Requirements: 7.1_
  
  - [ ] 24.2 Create ShareDialog component
    - Display modal with network selection (Bluesky, Mastodon)
    - Show article title and URL preview
    - Check authentication status for each network
    - Prompt to authenticate if needed
    - Implement share confirmation
    - Show success/error messages
    - Provide retry option on failure
    - _Requirements: 7.1, 7.4, 7.6, 7.7_
  
  - [ ] 24.3 Create social authentication flow
    - Implement OAuth redirect handling
    - Store tokens after successful authentication
    - Update UI to show connected status
    - _Requirements: 7.6_

- [ ] 25. UI/UX polish and refinements
  - [ ] 25.1 Enhance error handling across application
    - Implement consistent error message display
    - Add user-friendly error messages
    - Implement error boundaries in React
    - Add retry mechanisms where appropriate
    - _Requirements: 2.3, 3.7, 7.7_
  
  - [ ] 25.2 Improve loading states
    - Add loading spinners for async operations
    - Implement skeleton screens for news feed
    - Add progress indicators for long operations
    - _Requirements: 9.1_
  
  - [ ] 25.3 Optimize performance
    - Implement React.memo for expensive components
    - Add virtual scrolling for long lists
    - Optimize bundle size with code splitting
    - Implement lazy loading for routes
    - _Requirements: 9.1_
  
  - [ ] 25.4 Enhance accessibility
    - Add ARIA labels to interactive elements
    - Ensure keyboard navigation works
    - Test with screen readers
    - Add focus indicators
    - _Requirements: 9.1_
  
  - [ ] 25.5 Mobile responsiveness
    - Test on various screen sizes
    - Optimize touch targets
    - Implement mobile-friendly navigation
    - Test on actual mobile devices
    - _Requirements: 9.1_

- [ ] 26. Add monitoring and health checks
  - [ ] 26.1 Implement health check endpoint
    - Create GET /api/health endpoint
    - Check database connectivity
    - Check Redis connectivity
    - Return service status
    - _Requirements: 9.7_
  
  - [ ] 26.2 Add application logging
    - Implement structured logging
    - Log authentication events
    - Log API errors
    - Log external API failures
    - _Requirements: 9.6_
  
  - [ ] 26.3 Set up monitoring metrics
    - Track response times
    - Track error rates
    - Track active users
    - Track popular categories
    - _Requirements: 9.7_

- [ ] 27. Documentation and deployment preparation
  - [ ] 27.1 Create README documentation
    - Write setup instructions
    - Document architecture overview
    - Add API documentation
    - Include troubleshooting guide
    - _Requirements: 10.6_
  
  - [ ] 27.2 Create environment configuration templates
    - Create .env.example file
    - Document all environment variables
    - Add configuration for different environments
    - _Requirements: 10.7_
  
  - [ ] 27.3 Set up Docker deployment
    - Create Dockerfile for backend
    - Create Dockerfile for frontend
    - Update docker-compose.yml for production
    - Test containerized deployment
    - _Requirements: 9.8_
  
  - [ ] 27.4 Prepare for version control
    - Ensure .gitignore is complete
    - Create branch structure (main + stage branches)
    - Set up pull request templates
    - Document branching strategy
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5_

- [ ] 28. Final checkpoint - Stage 5 Complete
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional property-based tests that can be skipped for faster MVP delivery
- Each task references specific requirements for traceability
- Property tests validate universal correctness properties from the design document
- Unit tests (not marked with `*`) validate specific examples and edge cases
- Checkpoints ensure incremental validation at the end of each stage
- All code should be committed to feature branches and merged via pull requests
- Environment variables must be configured before running the application
- External API keys (NewsAPI, Bluesky, Mastodon) are required for full functionality
