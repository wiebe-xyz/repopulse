# RepoPulse - Project Start Document

> A "Reddit for repositories that need love" - where developers submit repos for community feedback, discussion, and gamified improvement tracking.

**Version:** 1.0
**Last Updated:** January 2026
**Author:** Wiebe

---

## Executive Summary

RepoPulse is a platform where developers can submit GitHub repositories that could use community attention. Users discuss projects, suggest improvements, and track "glow-ups" through gamification. The platform serves as both a discovery mechanism for interesting projects and a motivational tool for maintainers.

### Core Value Propositions

|Stakeholder|Value|
|---|---|
|**Repo Owners**|Rapid feedback, community engagement, motivation through gamification|
|**Contributors**|Discover interesting projects, earn reputation, learn from discussions|
|**Lurkers**|Curated feed of repos worth watching, trending discoveries|

---

## Technical Architecture

### Technology Stack

|Layer|Technology|Rationale|
|---|---|---|
|**Frontend**|SvelteKit|Learning opportunity, excellent DX, good performance|
|**API Gateway**|Go + gRPC-Gateway|High performance, REST↔gRPC transcoding|
|**Services (Performance)**|Go|Gateway, realtime/WebSocket hub|
|**Services (Integration)**|Python|GitHub API, Neo4j, Elasticsearch (mature libraries)|
|**Graph Database**|Neo4j|Relationship-centric data model|
|**Search Engine**|Elasticsearch|Full-text search, trending algorithms|
|**Cache/Pubsub**|Redis|Sessions, real-time events, leaderboard caching|
|**Task Runner**|Taskfile|Multi-service orchestration|
|**Container Orchestration**|k3s|Lightweight Kubernetes for home lab|
|**CI/CD**|GitHub Actions|Native integration, industry standard|
|**Observability**|OpenTelemetry + Jaeger + Prometheus|Distributed tracing, metrics|
|**Inter-service Communication**|gRPC|Type safety, performance, showcase value|

### Service Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                  CLIENTS                                     │
│                    (SvelteKit Web App, Future Mobile)                       │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            GATEWAY (Go)                                      │
│         REST API ─── gRPC-Gateway ─── Auth ─── Rate Limiting                │
│                            WebSocket Proxy                                   │
└─────────────────────────────────────────────────────────────────────────────┘
           │              │              │              │              │
           ▼              ▼              ▼              ▼              ▼
    ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
    │   Repo   │   │  Graph   │   │  Search  │   │ Realtime │   │  Worker  │
    │ Service  │   │ Service  │   │ Service  │   │ Service  │   │ Service  │
    │ (Python) │   │ (Python) │   │ (Python) │   │   (Go)   │   │ (Python) │
    └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
           │              │              │              │              │
           ▼              ▼              ▼              ▼              ▼
    ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────────────────────┐
    │  GitHub  │   │  Neo4j   │   │ Elastic  │   │          Redis           │
    │   API    │   │          │   │ Search   │   │  (Sessions/PubSub/Cache) │
    └──────────┘   └──────────┘   └──────────┘   └──────────────────────────┘
```

### Service Responsibilities

#### Gateway Service (Go)

- HTTP/REST ingress with gRPC-Gateway transcoding
- GitHub OAuth flow (login, callback, token refresh)
- JWT session management with Redis-backed revocation
- Rate limiting per user/IP
- WebSocket upgrade proxying to Realtime service
- Request routing to downstream gRPC services
- OpenTelemetry instrumentation

#### Repo Service (Python)

- GitHub API integration (repo metadata, README fetching, webhooks)
- Repo submission validation and lifecycle
- Webhook receiver for real-time GitHub events
- Periodic sync jobs coordination
- Repository health scoring algorithms

#### Graph Service (Python)

- All Neo4j interactions
- User, Repo, Discussion, Comment node management
- Relationship management (upvotes, follows, contributions)
- Karma/reputation calculations via graph traversals
- Leaderboard queries
- Related repos via graph algorithms

#### Search Service (Python)

- Elasticsearch index management
- README and discussion content indexing
- Full-text search with relevance scoring
- Faceted search (language, tags, activity level)
- Trending calculations based on velocity metrics

#### Realtime Service (Go)

- WebSocket connection hub
- Redis PubSub subscription
- Real-time leaderboard broadcasting
- User notification delivery
- Connection state management
- Heartbeat/reconnection handling

#### Worker Service (Python)

- Scheduled job execution (APScheduler)
- Background task processing
- Event publishing to Redis

---

## Data Model

### Graph Schema (Neo4j)

```
(:User {
  id: UUID,
  github_id: String,
  username: String,
  avatar_url: String,
  karma: Integer,
  created_at: DateTime
})

(:Repo {
  id: UUID,
  github_id: String,
  owner: String,
  name: String,
  description: String,
  language: String,
  stars: Integer,
  forks: Integer,
  open_issues: Integer,
  pulse_score: Float,
  submitted_at: DateTime,
  last_synced_at: DateTime
})

(:Discussion {
  id: UUID,
  title: String,
  body: String,
  created_at: DateTime,
  updated_at: DateTime
})

(:Comment {
  id: UUID,
  body: String,
  created_at: DateTime,
  updated_at: DateTime
})

(:Tag {
  name: String
})

(:Badge {
  id: String,
  name: String,
  description: String,
  icon: String
})

(:Notification {
  id: UUID,
  type: String,
  payload: JSON,
  read: Boolean,
  created_at: DateTime
})

// Relationships
(:User)-[:SUBMITTED]->(:Repo)
(:User)-[:UPVOTED]->(:Repo)
(:User)-[:UPVOTED]->(:Discussion)
(:User)-[:UPVOTED]->(:Comment)
(:User)-[:FOLLOWS]->(:User)
(:User)-[:FOLLOWS]->(:Repo)
(:User)-[:CREATED]->(:Discussion)
(:User)-[:CREATED]->(:Comment)
(:User)-[:EARNED]->(:Badge)
(:User)-[:HAS_NOTIFICATION]->(:Notification)
(:Discussion)-[:ABOUT]->(:Repo)
(:Discussion)-[:HAS_COMMENT]->(:Comment)
(:Comment)-[:REPLIES_TO]->(:Comment)
(:Repo)-[:TAGGED_WITH]->(:Tag)
```

### Elasticsearch Indices

```json
// repos index
{
  "id": "uuid",
  "github_full_name": "owner/repo",
  "description": "text",
  "readme_content": "text",
  "language": "keyword",
  "tags": ["keyword"],
  "stars": "integer",
  "pulse_score": "float",
  "submitted_at": "date",
  "last_activity": "date"
}

// discussions index
{
  "id": "uuid",
  "repo_id": "uuid",
  "title": "text",
  "body": "text",
  "author_username": "keyword",
  "created_at": "date",
  "comment_count": "integer"
}
```

### Redis Key Patterns

```
# Sessions
session:{session_id} -> JWT claims (TTL: 24h)

# Leaderboards (sorted sets)
leaderboard:repos:weekly -> {repo_id: score}
leaderboard:repos:alltime -> {repo_id: score}
leaderboard:users:weekly -> {user_id: karma}
leaderboard:users:alltime -> {user_id: karma}

# Caching
cache:repo:{repo_id} -> serialized repo data (TTL: 5min)
cache:trending -> serialized trending list (TTL: 5min)

# PubSub channels
channel:leaderboard:updated
channel:repo:{repo_id}:activity
channel:user:{user_id}:notifications
```

---

## gRPC Service Definitions

### Repo Service

```protobuf
syntax = "proto3";
package repopulse.repo.v1;

service RepoService {
  // Submit a new repo to the platform
  rpc SubmitRepo(SubmitRepoRequest) returns (Repo);

  // Get repo by ID
  rpc GetRepo(GetRepoRequest) returns (Repo);

  // Get repo by GitHub full name (owner/repo)
  rpc GetRepoByName(GetRepoByNameRequest) returns (Repo);

  // List repos submitted by a user
  rpc ListUserRepos(ListUserReposRequest) returns (ListReposResponse);

  // Trigger a sync of repo metadata from GitHub
  rpc SyncRepo(SyncRepoRequest) returns (SyncRepoResponse);

  // Process incoming GitHub webhook
  rpc HandleWebhook(WebhookRequest) returns (WebhookResponse);
}

message Repo {
  string id = 1;
  string github_id = 2;
  string owner = 3;
  string name = 4;
  string description = 5;
  string language = 6;
  int32 stars = 7;
  int32 forks = 8;
  int32 open_issues = 9;
  float pulse_score = 10;
  string submitted_by = 11;
  google.protobuf.Timestamp submitted_at = 12;
  google.protobuf.Timestamp last_synced_at = 13;
}
```

### Graph Service

```protobuf
syntax = "proto3";
package repopulse.graph.v1;

service GraphService {
  // User management
  rpc CreateUser(CreateUserRequest) returns (User);
  rpc GetUser(GetUserRequest) returns (User);
  rpc GetUserByGitHubId(GetUserByGitHubIdRequest) returns (User);

  // Social actions
  rpc Upvote(UpvoteRequest) returns (UpvoteResponse);
  rpc RemoveUpvote(RemoveUpvoteRequest) returns (RemoveUpvoteResponse);
  rpc Follow(FollowRequest) returns (FollowResponse);
  rpc Unfollow(UnfollowRequest) returns (UnfollowResponse);

  // Discussions
  rpc CreateDiscussion(CreateDiscussionRequest) returns (Discussion);
  rpc GetDiscussion(GetDiscussionRequest) returns (Discussion);
  rpc ListRepoDiscussions(ListRepoDiscussionsRequest) returns (ListDiscussionsResponse);

  // Comments
  rpc CreateComment(CreateCommentRequest) returns (Comment);
  rpc ListDiscussionComments(ListDiscussionCommentsRequest) returns (ListCommentsResponse);

  // Reputation
  rpc GetUserKarma(GetUserKarmaRequest) returns (KarmaResponse);
  rpc GetLeaderboard(GetLeaderboardRequest) returns (LeaderboardResponse);

  // Discovery
  rpc GetRelatedRepos(GetRelatedReposRequest) returns (RelatedReposResponse);
  rpc GetUserFeed(GetUserFeedRequest) returns (FeedResponse);

  // Badges
  rpc GetUserBadges(GetUserBadgesRequest) returns (BadgesResponse);
  rpc AwardBadge(AwardBadgeRequest) returns (AwardBadgeResponse);

  // Notifications
  rpc CreateNotification(CreateNotificationRequest) returns (Notification);
  rpc GetUserNotifications(GetUserNotificationsRequest) returns (NotificationsResponse);
  rpc MarkNotificationRead(MarkNotificationReadRequest) returns (MarkNotificationReadResponse);
}
```

### Search Service

```protobuf
syntax = "proto3";
package repopulse.search.v1;

service SearchService {
  // Indexing
  rpc IndexRepo(IndexRepoRequest) returns (IndexResponse);
  rpc IndexDiscussion(IndexDiscussionRequest) returns (IndexResponse);
  rpc DeleteFromIndex(DeleteFromIndexRequest) returns (DeleteResponse);

  // Search
  rpc Search(SearchRequest) returns (SearchResponse);
  rpc SearchRepos(SearchReposRequest) returns (SearchReposResponse);
  rpc SearchDiscussions(SearchDiscussionsRequest) returns (SearchDiscussionsResponse);

  // Discovery
  rpc GetTrending(GetTrendingRequest) returns (TrendingResponse);
  rpc GetReposByTag(GetReposByTagRequest) returns (SearchReposResponse);
  rpc GetReposByLanguage(GetReposByLanguageRequest) returns (SearchReposResponse);
}
```

### Realtime Service

```protobuf
syntax = "proto3";
package repopulse.realtime.v1;

service RealtimeService {
  // Server-streaming for real-time updates
  rpc Subscribe(SubscribeRequest) returns (stream Event);

  // Notification management (also available via Graph service)
  rpc GetNotifications(GetNotificationsRequest) returns (NotificationsResponse);
  rpc MarkRead(MarkReadRequest) returns (MarkReadResponse);
  rpc MarkAllRead(MarkAllReadRequest) returns (MarkAllReadResponse);
}

message SubscribeRequest {
  repeated string channels = 1; // e.g., ["leaderboard", "repo:123", "user:456"]
}

message Event {
  string channel = 1;
  string type = 2;
  google.protobuf.Struct payload = 3;
  google.protobuf.Timestamp timestamp = 4;
}
```

---

## Background Jobs

### Cron Schedule

|Job|Service|Frequency|Description|
|---|---|---|---|
|`repo-sync`|worker|Every 30 min|Sync stars, forks, issues from GitHub for active repos|
|`readme-indexer`|worker|Daily + on submit|Fetch and index README content|
|`health-score-calc`|worker|Hourly|Recalculate pulse scores based on activity metrics|
|`leaderboard-snapshot`|worker|Every 5 min|Materialize leaderboards to Redis|
|`trending-calc`|worker|Every 30 min|Calculate trending repos based on velocity|
|`badge-evaluator`|worker|Hourly|Check and award earned badges|
|`streak-tracker`|worker|Daily (midnight)|Update contribution streaks|
|`stale-checker`|worker|Daily|Mark repos with no activity as stale|
|`dead-link-checker`|worker|Weekly|Verify repos still exist on GitHub|
|`notification-digest`|worker|Daily (9am)|Email digest of unread notifications|
|`analytics-rollup`|worker|Hourly|Aggregate events into daily stats|
|`soft-delete-cleanup`|worker|Daily|Purge soft-deleted content > 30 days|

### Event-Driven Jobs

|Trigger|Actions|
|---|---|
|Repo submitted|Validate repo, fetch metadata, index README, calculate initial score, notify followers|
|Discussion created|Index to ES, notify repo owner and followers|
|Comment posted|Update discussion activity, notify mentioned users, notify discussion author|
|Upvote received|Update counters, check badge thresholds, update karma|
|GitHub webhook received|Sync repo data, notify relevant users, update scores|

---

## Authentication & Authorization

### GitHub OAuth Flow

```
1. User clicks "Login with GitHub"
2. Redirect to GitHub OAuth authorize URL
3. User approves, GitHub redirects to callback with code
4. Gateway exchanges code for access token
5. Gateway fetches user profile from GitHub API
6. Graph service creates/updates user node
7. Gateway creates JWT session, stores in Redis
8. JWT returned to client as httpOnly cookie
```

### JWT Structure

```json
{
  "sub": "user-uuid",
  "github_id": "12345",
  "username": "wiebe",
  "exp": 1234567890,
  "iat": 1234567890
}
```

### Authorization Rules

|Resource|Create|Read|Update|Delete|
|---|---|---|---|---|
|Repo (submit)|Authenticated|Public|Owner|Owner|
|Discussion|Authenticated|Public|Author|Author|
|Comment|Authenticated|Public|Author|Author|
|Upvote|Authenticated|-|-|Author|
|Follow|Authenticated|-|-|Author|
|User Profile|-|Public|Self|-|

---

## Developer Experience & Tooling

### Local Development

```yaml
# docker-compose.yml provides:
- Neo4j (7474, 7687)
- Elasticsearch (9200)
- Redis (6379)
- Jaeger (16686)
- grpcui per service (9001-9005)
```

### Developer Portal

A unified dashboard accessible at `localhost:9000` providing:

- Service health status (online/offline per service)
- Links to grpcui instances for each service
- Links to infrastructure UIs (Neo4j Browser, Kibana, Jaeger)
- Proto documentation
- Architecture diagrams
- Quick links to API documentation

### gRPC Tooling

|Tool|Purpose|Access|
|---|---|---|
|grpcui (per service)|Interactive gRPC exploration|localhost:900X|
|grpc-gateway + Swagger|REST API documentation|localhost:8080/swagger|
|buf generated docs|Proto reference documentation|/docs or GitHub Pages|

### Observability Stack

|Tool|Purpose|Access|
|---|---|---|
|Jaeger|Distributed tracing|localhost:16686|
|Prometheus|Metrics collection|localhost:9090|
|Grafana|Metrics visualization|localhost:3000|
|Neo4j Browser|Graph exploration|localhost:7474|
|Kibana|Elasticsearch/Logs|localhost:5601|

---

## Gamification System

### Pulse Score Algorithm

```python
def calculate_pulse_score(repo, since_submitted):
    """
    Pulse score measures improvement since submission.
    Higher score = more community activity and growth.
    """
    stars_gained = repo.current_stars - repo.stars_at_submission
    forks_gained = repo.current_forks - repo.forks_at_submission
    issues_closed = repo.issues_closed_since_submission
    prs_merged = repo.prs_merged_since_submission
    discussion_activity = repo.discussion_count + repo.comment_count

    score = (
        stars_gained * 10 +
        forks_gained * 20 +
        issues_closed * 15 +
        prs_merged * 25 +
        discussion_activity * 5
    )

    # Decay factor for older submissions (encourages fresh content)
    days_since = (now - repo.submitted_at).days
    decay = 1.0 / (1 + days_since / 30)

    return score * decay
```

### Karma System

```python
def calculate_user_karma(user):
    """
    User karma based on contributions and community recognition.
    """
    karma = 0

    # Content creation
    karma += user.repos_submitted * 10
    karma += user.discussions_created * 5
    karma += user.comments_created * 2

    # Recognition received
    karma += user.upvotes_received * 3
    karma += user.followers_count * 5

    # Contributions to others' repos
    karma += user.prs_merged_on_others * 20
    karma += user.issues_closed_on_others * 10

    return karma
```

### Badges

|Badge|Criteria|Icon|
|---|---|---|
|First Pulse|Submit your first repo|🌟|
|Conversation Starter|Create 10 discussions|💬|
|Helpful|50 upvotes received on comments|🤝|
|Streak Master|30-day activity streak|🔥|
|Pulse Champion|Repo reaches #1 on weekly leaderboard|🏆|
|Community Pillar|1000+ karma|🏛️|
|Bug Squasher|Close 25 issues on submitted repos|🐛|
|PR Machine|10 PRs merged on others' repos|⚙️|

### Leaderboards

|Leaderboard|Scope|Refresh Rate|
|---|---|---|
|Top Repos (Weekly)|Highest pulse score this week|5 min|
|Top Repos (All Time)|Highest pulse score ever|5 min|
|Rising Stars|Fastest growing pulse score|5 min|
|Top Contributors (Weekly)|Highest karma earned this week|5 min|
|Top Contributors (All Time)|Highest total karma|5 min|

---

## Project Structure

```
repopulse/
├── .github/
│   └── workflows/
│       ├── ci.yml              # Lint, test, build on PR
│       ├── deploy.yml          # Deploy to k3s on main
│       └── proto.yml           # Generate proto on change
├── proto/
│   ├── buf.yaml
│   ├── buf.gen.yaml
│   └── repopulse/
│       ├── repo/v1/
│       │   └── repo.proto
│       ├── graph/v1/
│       │   └── graph.proto
│       ├── search/v1/
│       │   └── search.proto
│       └── realtime/v1/
│           └── realtime.proto
├── services/
│   ├── gateway/                # Go
│   │   ├── cmd/
│   │   ├── internal/
│   │   ├── Dockerfile
│   │   ├── Taskfile.yml
│   │   └── go.mod
│   ├── realtime/               # Go
│   │   ├── cmd/
│   │   ├── internal/
│   │   ├── Dockerfile
│   │   ├── Taskfile.yml
│   │   └── go.mod
│   ├── repo/                   # Python
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   ├── Taskfile.yml
│   │   └── pyproject.toml
│   ├── graph/                  # Python
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   ├── Taskfile.yml
│   │   └── pyproject.toml
│   ├── search/                 # Python
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   ├── Taskfile.yml
│   │   └── pyproject.toml
│   └── worker/                 # Python
│       ├── src/
│       ├── tests/
│       ├── Dockerfile
│       ├── Taskfile.yml
│       └── pyproject.toml
├── web/                        # SvelteKit
│   ├── src/
│   │   ├── routes/
│   │   ├── lib/
│   │   └── app.html
│   ├── static/
│   ├── Dockerfile
│   ├── Taskfile.yml
│   ├── package.json
│   └── svelte.config.js
├── pkg/                        # Shared Go packages
│   ├── auth/
│   ├── middleware/
│   └── telemetry/
├── shared/                     # Shared Python packages
│   ├── models/
│   ├── utils/
│   └── pyproject.toml
├── tools/
│   └── devportal/              # Developer portal
├── k8s/
│   ├── base/
│   │   ├── namespace.yaml
│   │   ├── infrastructure/
│   │   │   ├── neo4j/
│   │   │   ├── elasticsearch/
│   │   │   ├── redis/
│   │   │   └── kustomization.yaml
│   │   ├── services/
│   │   │   ├── gateway/
│   │   │   ├── repo/
│   │   │   ├── graph/
│   │   │   ├── search/
│   │   │   ├── realtime/
│   │   │   ├── worker/
│   │   │   └── kustomization.yaml
│   │   └── observability/
│   │       ├── jaeger/
│   │       ├── prometheus/
│   │       └── grafana/
│   └── overlays/
│       ├── local/
│       │   └── kustomization.yaml
│       └── prod/
│           └── kustomization.yaml
├── docker/
│   ├── gateway.Dockerfile
│   ├── realtime.Dockerfile
│   ├── python.Dockerfile       # Shared base for Python services
│   └── web.Dockerfile
├── docs/
│   ├── architecture.md
│   ├── api.md
│   ├── setup.md
│   └── contributing.md
├── docker-compose.yml
├── Taskfile.yml
├── README.md
├── LICENSE
└── .gitignore
```

---

## Milestones & Backlog

### Milestone 1: Foundation (Infrastructure & Proto)

**Goal:** Local development environment running with all infrastructure and gRPC contracts defined.

|Issue|Type|Priority|
|---|---|---|
|Initialize repository structure|setup|P0|
|Set up Taskfile with basic commands|setup|P0|
|Create docker-compose with Neo4j, ES, Redis|infra|P0|
|Set up buf and define proto structure|proto|P0|
|Define RepoService proto|proto|P0|
|Define GraphService proto|proto|P0|
|Define SearchService proto|proto|P0|
|Define RealtimeService proto|proto|P0|
|Configure buf.gen.yaml for Go and Python|proto|P0|
|Add Jaeger to docker-compose|infra|P1|
|Document local setup in README|docs|P1|

**Deliverable:** `task dev:infra` starts all infrastructure locally.

---

### Milestone 2: Core Services (Graph + Repo)

**Goal:** Users can authenticate and submit repos, data stored in Neo4j.

|Issue|Type|Priority|
|---|---|---|
|Scaffold Gateway service (Go)|backend|P0|
|Implement GitHub OAuth flow in Gateway|backend|P0|
|Implement JWT session management with Redis|backend|P0|
|Scaffold Graph service (Python)|backend|P0|
|Implement Neo4j connection and health check|backend|P0|
|Implement CreateUser in Graph service|backend|P0|
|Implement GetUser/GetUserByGitHubId|backend|P0|
|Scaffold Repo service (Python)|backend|P0|
|Implement GitHub API client (fetch repo metadata)|backend|P0|
|Implement SubmitRepo endpoint|backend|P0|
|Implement GetRepo/ListUserRepos|backend|P0|
|Add gRPC reflection to all services|backend|P1|
|Add grpcui containers to docker-compose|devex|P1|
|Write integration tests for auth flow|testing|P1|
|Add OpenTelemetry tracing to Gateway|observability|P2|
|Add OpenTelemetry tracing to Python services|observability|P2|

**Deliverable:** User can login via GitHub and submit a repo.

---

### Milestone 3: Search & Discovery

**Goal:** Repos are indexed and searchable, trending algorithm works.

|Issue|Type|Priority|
|---|---|---|
|Scaffold Search service (Python)|backend|P0|
|Implement Elasticsearch connection and health check|backend|P0|
|Create repos index with mapping|backend|P0|
|Implement IndexRepo endpoint|backend|P0|
|Implement Search endpoint|backend|P0|
|Implement GetTrending endpoint|backend|P0|
|Index README content on repo submission|backend|P0|
|Implement faceted search (language, tags)|backend|P1|
|Create discussions index|backend|P1|
|Implement SearchDiscussions endpoint|backend|P1|
|Add search suggestions/autocomplete|backend|P2|

**Deliverable:** Users can search repos and see trending list.

---

### Milestone 4: Social Features

**Goal:** Users can discuss repos, upvote, follow, and comment.

|Issue|Type|Priority|
|---|---|---|
|Implement Discussion node in Graph service|backend|P0|
|Implement CreateDiscussion endpoint|backend|P0|
|Implement ListRepoDiscussions endpoint|backend|P0|
|Implement Comment node and relationships|backend|P0|
|Implement CreateComment endpoint|backend|P0|
|Implement comment threading (REPLIES_TO)|backend|P0|
|Implement Upvote/RemoveUpvote endpoints|backend|P0|
|Implement Follow/Unfollow for users|backend|P0|
|Implement Follow/Unfollow for repos|backend|P0|
|Implement GetUserFeed (posts from followed users/repos)|backend|P1|
|Index discussions on creation|backend|P1|

**Deliverable:** Full discussion system with threading, upvotes, follows.

---

### Milestone 5: Gamification

**Goal:** Karma, pulse scores, badges, and leaderboards.

|Issue|Type|Priority|
|---|---|---|
|Implement pulse score calculation algorithm|backend|P0|
|Implement karma calculation algorithm|backend|P0|
|Implement GetUserKarma endpoint|backend|P0|
|Implement GetLeaderboard endpoint|backend|P0|
|Create Badge nodes and EARNED relationship|backend|P0|
|Implement badge evaluation logic|backend|P0|
|Implement AwardBadge endpoint|backend|P0|
|Implement GetUserBadges endpoint|backend|P0|
|Cache leaderboards in Redis|backend|P1|
|Implement streak tracking|backend|P1|
|Add more badge types|backend|P2|

**Deliverable:** Users see karma, badges, repos have pulse scores, leaderboards work.

---

### Milestone 6: Real-time & Notifications

**Goal:** WebSocket connection delivers live updates and notifications.

|Issue|Type|Priority|
|---|---|---|
|Scaffold Realtime service (Go)|backend|P0|
|Implement WebSocket hub with connection management|backend|P0|
|Implement Redis PubSub subscription|backend|P0|
|Implement Subscribe endpoint (server streaming)|backend|P0|
|Implement Notification node in Graph service|backend|P0|
|Implement CreateNotification endpoint|backend|P0|
|Implement GetUserNotifications endpoint|backend|P0|
|Implement MarkRead/MarkAllRead endpoints|backend|P0|
|Publish events from other services to Redis|backend|P0|
|Implement leaderboard broadcast|backend|P1|
|Implement activity notifications (upvotes, comments, follows)|backend|P1|
|Add WebSocket reconnection handling|backend|P1|

**Deliverable:** Real-time leaderboard updates, instant notifications.

---

### Milestone 7: Background Jobs

**Goal:** Worker service handles all scheduled tasks.

|Issue|Type|Priority|
|---|---|---|
|Scaffold Worker service with APScheduler|backend|P0|
|Implement repo-sync job (GitHub metadata refresh)|backend|P0|
|Implement readme-indexer job|backend|P0|
|Implement health-score-calc job|backend|P0|
|Implement leaderboard-snapshot job|backend|P0|
|Implement trending-calc job|backend|P0|
|Implement badge-evaluator job|backend|P0|
|Implement streak-tracker job|backend|P1|
|Implement stale-checker job|backend|P1|
|Implement dead-link-checker job|backend|P2|
|Implement notification-digest job (email)|backend|P2|
|Implement analytics-rollup job|backend|P2|
|Implement soft-delete-cleanup job|backend|P2|

**Deliverable:** All background jobs running on schedule.

---

### Milestone 8: GitHub Webhooks

**Goal:** Real-time updates when repos receive activity on GitHub.

|Issue|Type|Priority|
|---|---|---|
|Design webhook registration flow|design|P0|
|Implement webhook receiver endpoint in Repo service|backend|P0|
|Handle star/unstar events|backend|P0|
|Handle fork events|backend|P0|
|Handle issue opened/closed events|backend|P0|
|Handle PR merged events|backend|P0|
|Publish webhook events to Redis|backend|P0|
|Update pulse score on webhook events|backend|P1|
|Notify repo owner on significant events|backend|P1|
|Add webhook management UI (enable/disable)|frontend|P2|

**Deliverable:** Repo stats update in real-time from GitHub activity.

---

### Milestone 9: Frontend (SvelteKit)

**Goal:** Fully functional web application.

|Issue|Type|Priority|
|---|---|---|
|Initialize SvelteKit project with Tailwind|frontend|P0|
|Implement layout with navigation|frontend|P0|
|Implement GitHub OAuth login flow|frontend|P0|
|Implement auth state management (stores)|frontend|P0|
|Create home page with trending repos|frontend|P0|
|Create repo detail page|frontend|P0|
|Create repo submission form|frontend|P0|
|Implement search page with filters|frontend|P0|
|Create user profile page|frontend|P0|
|Implement discussion list component|frontend|P0|
|Implement discussion detail with comments|frontend|P0|
|Implement comment composer with threading|frontend|P0|
|Implement upvote buttons|frontend|P0|
|Implement follow buttons|frontend|P0|
|Create leaderboard page|frontend|P1|
|Implement WebSocket connection store|frontend|P1|
|Implement real-time leaderboard updates|frontend|P1|
|Create notifications dropdown|frontend|P1|
|Implement real-time notifications|frontend|P1|
|Create user settings page|frontend|P2|
|Add loading states and error handling|frontend|P2|
|Implement infinite scroll for feeds|frontend|P2|
|Add keyboard shortcuts|frontend|P2|

**Deliverable:** Complete, functional web UI.

---

### Milestone 10: Kubernetes Deployment

**Goal:** Full deployment to k3s cluster with proper manifests.

|Issue|Type|Priority|
|---|---|---|
|Create namespace and base kustomization|infra|P0|
|Create Neo4j StatefulSet with persistent storage|infra|P0|
|Create Elasticsearch StatefulSet|infra|P0|
|Create Redis Deployment|infra|P0|
|Create Gateway Deployment + Service|infra|P0|
|Create Repo Service Deployment|infra|P0|
|Create Graph Service Deployment|infra|P0|
|Create Search Service Deployment|infra|P0|
|Create Realtime Service Deployment|infra|P0|
|Create Worker CronJob manifests|infra|P0|
|Create Web Deployment + Service|infra|P0|
|Create Ingress with TLS|infra|P0|
|Create ConfigMaps for service configuration|infra|P0|
|Create Secrets for credentials|infra|P0|
|Set up local overlay (resource limits, replicas)|infra|P1|
|Set up prod overlay|infra|P1|
|Add health probes to all deployments|infra|P1|
|Create HorizontalPodAutoscaler for Gateway|infra|P2|
|Add NetworkPolicies|infra|P2|
|Document deployment process|docs|P1|

**Deliverable:** `kubectl apply -k k8s/overlays/local` deploys entire stack.

---

### Milestone 11: CI/CD & Polish

**Goal:** Automated testing, building, and deployment pipeline.

|Issue|Type|Priority|
|---|---|---|
|Create CI workflow (lint, test on PR)|cicd|P0|
|Add Go linting (golangci-lint)|cicd|P0|
|Add Python linting (ruff, mypy)|cicd|P0|
|Add proto linting (buf lint)|cicd|P0|
|Create Docker build workflow|cicd|P0|
|Set up container registry (ghcr.io)|cicd|P0|
|Create deploy workflow for k3s|cicd|P0|
|Add proto generation workflow|cicd|P1|
|Add code coverage reporting|cicd|P1|
|Create GitHub release workflow|cicd|P2|
|Write comprehensive README|docs|P0|
|Write architecture documentation|docs|P1|
|Write API documentation|docs|P1|
|Write contributing guide|docs|P2|
|Create developer portal|devex|P1|
|Add Grafana dashboards|observability|P2|

**Deliverable:** Push to main triggers full test, build, deploy pipeline.

---

### Milestone 12: Future Enhancements (Backlog)

**Goal:** Ideas for future development.

|Issue|Type|Priority|
|---|---|---|
|Email notifications (SendGrid/SES integration)|feature|P2|
|Weekly digest emails|feature|P2|
|Discord/Slack webhook integration for repo owners|feature|P2|
|Mobile-responsive design improvements|frontend|P2|
|Dark mode|frontend|P2|
|Repository categorization/taxonomy|feature|P2|
|Code quality analysis integration|feature|P3|
|AI-powered repo improvement suggestions|feature|P3|
|Migrate worker to task queue (Celery/Dramatiq)|backend|P3|
|Add rate limiting per endpoint|backend|P2|
|Implement soft deletes for all entities|backend|P2|
|Add admin dashboard|feature|P3|
|SSO support (OIDC)|feature|P3|
|API rate limit dashboard for users|feature|P3|

---

## Success Criteria

### MVP (Milestones 1-6)

- [ ] User can login with GitHub
- [ ] User can submit their repo
- [ ] Repos are searchable
- [ ] Users can discuss repos
- [ ] Basic gamification (karma, pulse score) visible
- [ ] Running on k3s cluster

### Full Release (Milestones 1-11)

- [ ] All background jobs operational
- [ ] Real-time leaderboards
- [ ] Notifications working
- [ ] GitHub webhooks integrated
- [ ] Full CI/CD pipeline
- [ ] Documentation complete

---

## Risk Register

|Risk|Likelihood|Impact|Mitigation|
|---|---|---|---|
|GitHub API rate limits|Medium|High|Cache aggressively, use user tokens, implement backoff|
|Neo4j performance at scale|Low|Medium|Index properly, use APOC for complex queries, monitor|
|Elasticsearch index bloat|Medium|Medium|Implement index lifecycle policies, clean old data|
|WebSocket connection limits|Low|Medium|Horizontal scaling of Realtime service, connection pooling|
|Scope creep|High|High|Stick to milestone deliverables, defer to backlog|

---

## Glossary

|Term|Definition|
|---|---|
|**Pulse Score**|Metric measuring a repo's improvement since submission|
|**Karma**|User reputation points earned through contributions|
|**Glow Up**|The process of a repo improving through community attention|
|**Discussion**|A top-level post about a repo|
|**Streak**|Consecutive days of platform activity|

---

## Appendix: Example API Calls

### Submit a Repo

```bash
grpcurl -plaintext \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"github_url": "https://github.com/owner/repo"}' \
  localhost:50051 repopulse.repo.v1.RepoService/SubmitRepo
```

### Search Repos

```bash
grpcurl -plaintext \
  -d '{"query": "rust cli tool", "language": "rust", "limit": 10}' \
  localhost:50051 repopulse.search.v1.SearchService/SearchRepos
```

### Get Leaderboard

```bash
grpcurl -plaintext \
  -d '{"type": "WEEKLY", "limit": 10}' \
  localhost:50051 repopulse.graph.v1.GraphService/GetLeaderboard
```
