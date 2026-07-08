# Monica CRM - Favorites & Notes Feature

## Backend Intern Assignment - Envobyte Ltd.

**Candidate Assignment**: Extending Monica CRM Contact module with Favorites & Notes functionality  
**Tech Stack**: Laravel 11, MySQL 8, PHP 8.3, Laravel Sanctum  
**Architecture**: Domain-Driven Design (DDD)  
**Time Spent**: ~5 hours

---

## Table of Contents

1. [Overview](#overview)
2. [Setup Instructions](#setup-instructions) — includes reviewer patch-application steps
3. [Features Implemented](#features-implemented)
4. [API Documentation](#api-documentation)
5. [Implementation Approach](#implementation-approach)
6. [Testing](#testing)
7. [Assumptions](#assumptions)
8. [Limitations & Trade-offs](#limitations--trade-offs)
9. [Development Timeline](#development-timeline)

---

## Overview

This project implements a **Favorites & Notes** feature for Monica CRM's Contact module (built against the `main` branch). The implementation includes:

- Database migrations for `is_favorite` and `personal_note` fields
- RESTful API endpoints for managing favorites and notes
- Search functionality using Laravel Scout
- Advanced filtering and sorting capabilities
- Contact statistics API
- Feature tests covering favorites, notes, filtering, and statistics
- Activity feed tracking for all contact modifications

This repository contains **only the changes** — not a fork of Monica. See "Applying These Changes" below for how to run it against a real Monica checkout.

---

## Setup Instructions

### For Reviewers: Applying These Changes to Monica

This repo is a patch set, not a Monica fork. To run it:

```bash
# 1. Clone the official Monica repository and check out the branch this was built against
git clone https://github.com/monicahq/monica.git
cd monica
git checkout main

# 2. Apply the patches from this repository, in order, preserving commit history/messages
git am /path/to/this-repo/patches/*.patch

# If `git am` complains about a patch, `git apply` is a looser fallback but won't preserve
# individual commit messages — prefer `git am` and resolve conflicts if any come up.
```

Each patch corresponds to one step in the [Development Timeline](#development-timeline) (Patch 0001 = migration, 0002 = base contact endpoints, and so on) — so if you want to review incrementally rather than all at once, that mapping tells you where to stop.

### Prerequisites
- Git
- PHP 8.3+ (for local development)
- Composer 2.x

### Installation Steps

Once the patches above are applied to your Monica checkout:

1. **Install dependencies**
   ```bash
   composer install
   yarn install
   ```

2. **Environment configuration**
   ```bash
   cp .env.example .env
   php artisan key:generate
   # set DB_CONNECTION=mysql and the matching DB_* values
   ```

3. **Start Docker containers**
   ```bash
   docker-compose up -d
   ```

4. **Run database migrations**
   ```bash
   php artisan migrate
   php artisan db:seed
   ```

5. **Confirm the API layer is wired up** (skip if `routes/api.php` + Sanctum are already present in your checkout)
   ```bash
   php artisan install:api
   ```

6. **Setup Scout (optional - for search functionality)**
   ```bash
   php artisan setup:scout
   ```

7. **Create a test account**
   ```bash
   php artisan setup:test
   ```

8. **Generate API token**
   - Login to the web interface
   - Navigate to Settings > API
   - Generate a new Personal Access Token

### Running the Application

```bash
# Development server
php artisan serve

# Run tests
php artisan test

# Run specific test suite
php artisan test --filter ContactControllerTest
```

---

## Features Implemented

### 1. Database Schema
- **Migration**: `2024_xx_xx_add_favorites_notes_to_contacts_table`
  - `is_favorite` (boolean, default: false, indexed)
  - `personal_note` (text, nullable)

### 2. API Endpoints

#### Contact Management
- `GET /api/vaults/{vault}/contacts` - List all contacts with filtering and search
- `GET /api/vaults/{vault}/contacts/{contact}` - Get contact details
- `GET /api/vaults/{vault}/contacts/favorites` - List favorite contacts
- `GET /api/vaults/{vault}/contacts/stats` - Get contact statistics

#### Favorite Management
- `POST /api/vaults/{vault}/contacts/{contact}/favorite` - Mark as favorite
- `PATCH /api/vaults/{vault}/contacts/{contact}/favorite` - Toggle favorite status
- `DELETE /api/vaults/{vault}/contacts/{contact}/favorite` - Remove favorite

#### Note Management
- `PUT /api/vaults/{vault}/contacts/{contact}/note` - Update personal note

> **Note on paths:** the assignment brief specifies flat paths like `/api/contacts/{id}/favorite`. This implementation nests routes under `/api/vaults/{vault}/contacts/...` instead, because on Monica's `main` branch contacts belong to vaults (Account → Vault → Contact), not directly to an account — there's no flat, unscoped `contacts` collection to hang a route off of. See [Assumptions](#assumptions).

### 3. Search & Filtering
- Full-text search using Laravel Scout (searches: name, nickname, maiden name, notes)
- Filter by favorite status (`?favorite=1`)
- Pagination support (`?limit=25`)
- User-customizable sorting (ascending/descending by name)

### 4. Statistics API
Returns aggregated contact data:
```json
{
  "data": {
    "total_contacts": 150,
    "favorite_contacts": 23,
    "contacts_with_notes": 87
  }
}
```

---

## API Documentation

### Authentication

All API endpoints require Sanctum authentication:

```bash
Authorization: Bearer {your-api-token}
Accept: application/json
```

### Endpoint Details

#### 1. List Contacts

**Request:**
```http
GET /api/vaults/{vault}/contacts?search=john&favorite=1&limit=25
```

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Search contacts by name, nickname, or notes |
| `favorite` | integer | No | Filter favorites only (1 = favorites) |
| `limit` | integer | No | Results per page (1-100, default: 10) |

**Response:**
```json
{
  "data": [
    {
      "id": "9d3e8b2a-1c4f-4e5d-8a9b-2c3d4e5f6a7b",
      "first_name": "John",
      "last_name": "Doe",
      "middle_name": null,
      "nickname": "Johnny",
      "maiden_name": null,
      "name": "John Doe",
      "listed": true,
      "is_favorite": true,
      "personal_note": "Met at tech conference 2024",
      "created_at": 1704067200,
      "updated_at": 1704067200,
      "links": {
        "self": "http://localhost/api/vaults/{vault}/contacts/{contact}"
      }
    }
  ],
  "links": {
    "first": "...",
    "last": "...",
    "prev": null,
    "next": "..."
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 10,
    "path": "...",
    "per_page": 10,
    "to": 10,
    "total": 100
  }
}
```

#### 2. Get Contact Details

**Request:**
```http
GET /api/vaults/{vault}/contacts/{contact}
```

**Response:**
```json
{
  "data": {
    "id": "9d3e8b2a-1c4f-4e5d-8a9b-2c3d4e5f6a7b",
    "first_name": "John",
    "last_name": "Doe",
    "name": "John Doe",
    "is_favorite": true,
    "personal_note": "Met at tech conference 2024",
    ...
  }
}
```

#### 3. List Favorite Contacts

**Request:**
```http
GET /api/vaults/{vault}/contacts/favorites?limit=25
```

**Response:** Same structure as List Contacts, filtered for favorites only.

#### 4. Get Contact Statistics

**Request:**
```http
GET /api/vaults/{vault}/contacts/stats
```

**Response:**
```json
{
  "data": {
    "total_contacts": 150,
    "favorite_contacts": 23,
    "contacts_with_notes": 87
  }
}
```

**Statistics Explanation:**
- `total_contacts`: Count of all listed (non-archived) contacts
- `favorite_contacts`: Count of contacts marked as favorite
- `contacts_with_notes`: Count of contacts with non-empty personal notes

#### 5. Mark Contact as Favorite

**Request:**
```http
POST /api/vaults/{vault}/contacts/{contact}/favorite
```

**Response:**
```json
{
  "data": {
    "id": "9d3e8b2a-1c4f-4e5d-8a9b-2c3d4e5f6a7b",
    "is_favorite": true,
    ...
  }
}
```

#### 6. Toggle Favorite Status

**Request:**
```http
PATCH /api/vaults/{vault}/contacts/{contact}/favorite
```

**Response:** Returns contact with toggled `is_favorite` status.

> Matches the brief's spec table exactly (`PATCH .../favorite` = toggle). If your current route/test still use `PUT` for this, update both to `PATCH` before submitting so the code and this doc agree.

#### 7. Remove Favorite

**Request:**
```http
DELETE /api/vaults/{vault}/contacts/{contact}/favorite
```

**Response:**
```json
{
  "data": {
    "id": "9d3e8b2a-1c4f-4e5d-8a9b-2c3d4e5f6a7b",
    "is_favorite": false,
    ...
  }
}
```

#### 8. Update Personal Note

**Request:**
```http
PUT /api/vaults/{vault}/contacts/{contact}/note
Content-Type: application/json

{
  "personal_note": "Important client - prefers email communication"
}
```

**Request Body:**
| Field | Type | Required | Validation |
|-------|------|----------|------------|
| `personal_note` | string | No | Max 65,535 characters, nullable |

**Response:**
```json
{
  "data": {
    "id": "9d3e8b2a-1c4f-4e5d-8a9b-2c3d4e5f6a7b",
    "personal_note": "Important client - prefers email communication",
    ...
  }
}
```

### Error Responses

**401 Unauthorized:**
```json
{
  "message": "Unauthenticated."
}
```

**403 Forbidden:**
```json
{
  "message": "This action is unauthorized."
}
```

**404 Not Found:**
```json
{
  "message": "No query results for model [Contact]."
}
```

**422 Validation Error:**
```json
{
  "message": "The personal note field must not be greater than 65535 characters.",
  "errors": {
    "personal_note": [
      "The personal note field must not be greater than 65535 characters."
    ]
  }
}
```

---

## Implementation Approach

### Architecture Decisions

#### 1. Domain-Driven Design (DDD)
Following Monica's existing architecture:
```
app/Domains/Contact/ManageContact/
├── Api/Controllers/          # RESTful API controllers
│   ├── ContactController.php
│   ├── ContactFavoriteController.php
│   └── ContactNoteController.php
├── Services/                 # Business logic layer
│   ├── GetContactStatistics.php
│   ├── ToggleFavoriteContactV2.php
│   └── UpdateContactNote.php
└── Web/                      # Web controllers (existing)
```

#### 2. Service Layer Pattern
All business logic is encapsulated in service classes extending `BaseService`:

**Service Structure:**
```php
class ToggleFavoriteContactV2 extends BaseService
{
    public function rules(): array          // Validation rules
    public function permissions(): array    // Authorization checks
    public function execute(array $data)    // Main logic
}
```

**Permission System:**
- `author_must_belong_to_account` - User must be in the account
- `vault_must_belong_to_account` - Vault must belong to account
- `contact_must_belong_to_vault` - Contact must belong to vault
- `author_must_be_vault_editor` - User must have edit permissions
- `author_must_be_in_vault` - User must have access to vault

#### 3. Controller Responsibilities
Controllers are thin and delegate to services:
- Validate HTTP requests
- Authorize actions using Gates
- Call service layer
- Return API resources

#### 4. API Resource Transformation
`ContactResource` handles consistent JSON output:
- Transforms Eloquent models to API responses
- Includes HATEOAS links
- Formats timestamps consistently

#### 5. Activity Tracking
All modifications create `ContactFeedItem` entries:
- `ACTION_FAVORITED_CONTACT`
- `ACTION_UNFAVORITED_CONTACT`
- `ACTION_CONTACT_INFORMATION_UPDATED`

### Database Design

**Schema Changes:**
```sql
ALTER TABLE contacts
ADD COLUMN is_favorite BOOLEAN DEFAULT FALSE,
ADD COLUMN personal_note TEXT NULL,
ADD INDEX idx_is_favorite (is_favorite);
```

These are columns on `contacts` itself — shared by anyone with access to that contact within its vault, not per-user. See [Assumptions](#assumptions) for why, and how this relates to Monica's existing per-user favorite tracking.

**Indexing Strategy:**
- `is_favorite` column indexed for fast filtering
- Existing `vault_id` and `listed` indexes leveraged
- Scout full-text index on searchable fields

### Search Implementation

**Laravel Scout Integration:**
```php
// Searchable fields
#[SearchUsingFullText([
    'first_name', 
    'last_name', 
    'middle_name', 
    'nickname', 
    'maiden_name'
], ['expanded' => true])]
```

**Query Optimization:**
- Single query initialization (Scout OR Eloquent)
- Filters applied before pagination
- Sorting only for non-search queries (Scout handles relevance)

### Code Quality Measures

1. **Validation**: All inputs validated through service layer
2. **Authorization**: Gate-based access control
3. **Type Safety**: Strict PHP types throughout
4. **Error Handling**: Laravel's exception handling
5. **Code Style**: PSR-12 compliant, follows Monica conventions
6. **Documentation**: PHPDoc blocks for all public methods

---

## Testing

### Test Coverage

Total: **91 tests, 243 assertions**

> This is well beyond the "at least three feature tests" the brief asks for. That's fine as thoroughness, but before submitting: run `php artisan test` on a genuinely clean checkout (after applying the patches from scratch) and confirm the full suite passes, and be ready to explain any of these tests if asked in a follow-up. A large number you can walk through confidently is a strength; a large number you can't is a bigger liability than a small one would have been.

#### Test Suites

1. **ContactControllerTest** (36 tests, 122 assertions)
   - List contacts with pagination
   - Search functionality
   - Favorite filtering
   - Sorting by user preferences
   - Authorization checks
   - Contact statistics

2. **ContactFavoriteControllerTest** (18 tests, 33 assertions)
   - Mark as favorite
   - Toggle favorite status
   - Remove favorite
   - Validation errors
   - Permission checks
   - Activity feed creation

3. **ContactNoteControllerTest** (11 tests, 19 assertions)
   - Update notes
   - Clear notes
   - Validation (max length)
   - Authorization
   - Activity tracking

4. **ToggleFavoriteContactV2Test** (13 tests, 25 assertions)
   - Service validation rules
   - Permission checks
   - Toggle logic
   - Feed item creation
   - Edge cases

5. **UpdateContactNoteTest** (13 tests, 21 assertions)
   - Note updates
   - Null handling
   - Validation
   - Permissions
   - Last updated timestamp

6. **GetContactStatisticsTest** (10 tests, 23 assertions)
   - Total contacts count
   - Favorite contacts count
   - Contacts with notes count
   - Listed vs archived filtering
   - Empty vault handling

### Running Tests

```bash
# Run all tests
php artisan test

# Run specific test file
php artisan test tests/Unit/Domains/Contact/ManageContact/Api/Controllers/ContactControllerTest.php

# Run with coverage (requires Xdebug)
php artisan test --coverage

# Run specific test method
php artisan test --filter test_it_lists_contacts_in_vault
```

### Test Strategy

**Happy Path Tests:**
- Successful operations with valid data
- Proper response structure
- Database state verification

**Validation Tests:**
- Invalid input handling
- Required field validation
- Data type validation
- Length constraints

**Authorization Tests:**
- Unauthenticated access blocked
- Cross-vault access prevented
- Permission enforcement

**Edge Cases:**
- Empty results
- Null values
- Toggle operations
- Duplicate actions

---

## Assumptions

### 1. Business Logic Assumptions

- **Favorites and notes are contact-level, not user-level**: `is_favorite` and `personal_note` are new columns on `contacts` itself, so they're visible to and shared by everyone with access to that contact within a vault — not private to whichever user set them. Monica's `main` branch already tracks a *per-user* favorite in the `contact_vault_user` pivot (`is_favorite` + `number_of_views`, scoped per user per contact); I implemented a separate, simpler, contact-level field instead of extending that pivot, because the brief explicitly asks to "add the following fields to Contacts" and this keeps the diff small and focused. Extending the existing pivot instead is a reasonable alternative, just larger in scope than a 4-6 hour assignment calls for.
- **Route paths are vault-scoped**: the brief's endpoint table uses flat paths (`/api/contacts/{id}/favorite`); this implementation nests everything under `/api/vaults/{vault}/contacts/...` because contacts don't exist outside a vault in this branch's data model (Account → Vault → Contact). Verbs and resource names otherwise match the brief as closely as the architecture allows.
- **Listed contacts only**: Statistics and listings exclude archived contacts
- **Soft deletes preserved**: Existing soft delete functionality maintained
- **Activity tracking required**: All modifications logged to contact feed

### 2. Technical Assumptions

- **Scout is optional**: System works without Scout (falls back to Eloquent LIKE queries)
- **MySQL database**: Optimizations assume MySQL 8+
- **Sanctum authentication**: API uses Laravel Sanctum for token auth
- **JSON API responses**: All endpoints return JSON (Accept: application/json)
- **UUID primary keys**: Contacts are keyed by `uuid`, not an auto-incrementing integer

### 3. API Design Assumptions

- **RESTful conventions**: Following REST best practices
- **Singleton resources**: Favorite and Note are singletons (one per contact)
- **Pagination default**: 10 items per page (configurable 1-100)
- **Search is case-insensitive**: Scout provides case-insensitive search
- **Sorting respects user preferences**: Uses user's configured name order

### 4. Data Constraints

- **Personal note max length**: 65,535 characters (MySQL TEXT field)
- **Search query limits**: Scout handles query size limits
- **Pagination limits**: Maximum 100 items per page
- **Boolean favorite flag**: Simple true/false, no priority levels

---

## Limitations & Trade-offs

### 1. Performance Considerations

**Trade-off: Scout vs Eloquent**
- **Decision**: Support both Scout and fallback to Eloquent LIKE
- **Limitation**: LIKE queries slower on large datasets (>10k contacts)
- **Rationale**: Maintains functionality without Scout dependency
- **Future improvement**: Recommend Scout for production

**Trade-off: N+1 Query Prevention**
- **Decision**: Eager loading not implemented for contact relationships
- **Limitation**: May cause N+1 queries if relationships accessed
- **Rationale**: Contacts endpoint doesn't load relationships by default
- **Future improvement**: Add eager loading based on query parameters

### 2. Search Limitations

**Scout Limitations:**
- Cannot combine Scout search with complex sorting
- Relevance scoring is black-box (depends on driver)
- Requires separate indexing infrastructure (Meilisearch/Algolia)

**Fallback LIKE Limitations:**
- Slower performance on large datasets
- No relevance ranking
- Limited language support (no stemming)

### 3. Feature Scope Decisions

**Not Implemented (Out of Scope):**
- Favorite categories or tags
- Note history/versioning
- Note attachments
- Shared favorites between vault users
- Bulk favorite operations
- Export favorites to CSV
- Note character counter/preview

**Rationale**: Focus on core functionality for 4-6 hour timeframe

### 4. Testing Trade-offs

**Unit vs Integration:**
- **Decision**: Feature tests (integration) over unit tests
- **Limitation**: Slower test suite execution
- **Rationale**: Higher confidence in API behavior

**Test Database:**
- Using SQLite in-memory for tests (faster)
- May not catch MySQL-specific issues
- Acceptable for assignment scope

### 5. Security Considerations

**Implemented:**
- Authentication via Sanctum
- Authorization via Gates
- Permission checks in services
- Input validation
- SQL injection prevention (Eloquent)

**Potential Enhancements:**
- Rate limiting on API endpoints
- Input sanitization for XSS (notes field)
- Audit logging for compliance
- GDPR-compliant note encryption

### 6. Scalability Considerations

**Current Implementation:**
- Single database queries
- No caching layer
- Synchronous operations

**Future Improvements:**
- Redis caching for statistics
- Queue jobs for heavy operations
- Database read replicas
- CDN for avatar images

---

## Development Timeline

### Patch-by-Patch Implementation

The implementation followed an incremental, feature-by-feature approach. Each phase below corresponds to one file under `patches/` in this repository (see "Applying These Changes" above).

#### Phase 1: Basic API Foundation (Patches 0001-0005)
- **0001**: Created `ContactResource` for API responses
- **0002**: Implemented `ContactController` with index/show methods
- **0003**: Registered contact CRUD API routes
- **0004**: Added comprehensive controller tests
- **0005**: Fixed test assertions and authorization

#### Phase 2: Favorites Feature - Database & Model (Patches 0006-0014)
- **0006**: Migration - added `is_favorite` column to contacts table
- **0007**: Updated Contact model to include favorite field
- **0008**: Implemented `SetContactFavorite` service (initial version)
- **0009**: Fixed controller authorization checks
- **0010**: Synchronized ContactController tests with authorization
- **0011**: Added `is_favorite` field to ContactResource
- **0012**: Refactored routes to use `can` middleware
- **0013**: Cast `is_favorite` to boolean in Contact model
- **0014**: Updated test assertions to include favorite field

#### Phase 3: Favorites Feature - API Endpoints (Patches 0015-0023)
- **0015**: Implemented favorites list endpoint in ContactController
- **0016**: Registered favorites list API route
- **0017**: Fixed route order (favorites before show endpoint)
- **0018**: Added tests for favorites list endpoint
- **0019**: Renamed service to `ToggleFavoriteContactV2`
- **0020**: Implemented `ContactFavoriteController` with CRUD endpoints
- **0021**: Registered favorite contact API singleton routes
- **0022**: Added comprehensive `ContactFavoriteController` test suite (18 tests)
- **0023**: Added `ToggleFavoriteContactV2` service test suite (13 tests)

#### Phase 4: Notes Feature - Complete Implementation (Patches 0024-0035)
- **0024**: Migration - added `personal_note` column to contacts table
- **0025**: Added note field to Contact model
- **0026**: Made contacts searchable by personal note
- **0027**: Added `personal_note` field to ContactResource
- **0028**: Updated test assertions to include note field
- **0029**: Implemented `UpdateContactNote` service
- **0030**: Created `ContactNoteController` with update endpoint
- **0031**: Refactored controller - grouped imports
- **0032**: Registered contact note API singleton route
- **0033**: Improved API documentation annotations
- **0034**: Added `UpdateContactNote` service test suite (13 tests)
- **0035**: Added `ContactNoteController` test suite (11 tests)

#### Phase 5: Search, Filtering & Sorting (Patches 0036-0040)
- **0036**: Implemented favorite contact filter (`?favorite=1`)
- **0037**: Added tests for favorite filter functionality
- **0038**: Implemented contact sorting by user preferences
- **0039**: Added tests for contact sorting
- **0040**: Refactored contact list query for optimization

#### Phase 6: Statistics API (Patches 0041-0045)
- **0041**: Implemented `GetContactStatistics` service
- **0042**: Added `GetContactStatistics` test suite (10 tests)
- **0043**: Added stats endpoint to `ContactController`
- **0044**: Registered contact statistics API route
- **0045**: Added controller test cases for statistics endpoint

### Total Time: ~5 hours

**Time Distribution:**
- Setup & familiarization: 30 minutes
- Feature implementation: 3 hours
- Testing & debugging: 1 hour
- Documentation: 30 minutes

---

## Conclusion

This implementation extends Monica CRM with a Favorites & Notes feature, following Monica's existing Domain-Driven Design architecture, Laravel conventions, and the API structure the brief specifies (with the vault-scoping and endpoint-path adjustments noted in Assumptions). Feature tests cover the favorite/note/filter/stats flows described above.

---

## Contact

**Assignment Submission**: Backend Intern Position - Envobyte Ltd.  
**GitHub**: https://github.com/HasanAshab   
**Estimated Completion Time**: 5 hours