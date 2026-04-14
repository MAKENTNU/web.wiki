# MAKE Website - Project Structure Guide

Welcome to **MAKENTNU** - a comprehensive student makerspace management platform built with Django. This document explains the different components and applications that make up the website, designed to help new developers understand and contribute to the project.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Core Architecture](#core-architecture)
3. [Applications Guide](#applications-guide)
4. [Technology Stack](#technology-stack)
5. [How Components Interact](#how-components-interact)
6. [Getting Started for Developers](#getting-started-for-developers)

---

## Project Overview

**MAKE** (MAKENTNU) is a Django-based web platform for managing a student makerspace at NTNU. It handles member management, machine reservations, training courses, equipment catalogs, news/events, and internal tools. The platform is designed to be extensible with a modular Django application structure.

### Key Features

- **Machine Reservations**: Queue management for 3D printers, CNC machines, laser cutters, and other equipment
- **Training Courses**: Track user proficiency and control access to machines based on completed training
- **Member Management**: Internal member profiles with permissions and organizational structure
- **News & Events**: Publish articles and manage ticketed events
- **User Authentication**: Integrated with NTNU's Feide (OpenID Connect) for single sign-on
- **Skills Tracking**: User check-in presence and skill profiling
- **Documentation Wiki**: Versioned documentation system for internal guides

---

## Core Architecture

### Multi-Site Setup

The project uses **django-hosts** to support multiple subdomains under a single Django instance:
- **main**: www.makentnu.no (primary website)
- **docs**: docs.makentnu.no (internal documentation)
- **internal**: internal.makentnu.no (member-only tools)

See [web/hosts.py](web/src/web/hosts.py) for the subdomain configuration.

### Authentication

- **Primary**: OpenID Connect via NTNU's Feide/Dataporten
- **Fallback**: LDAP for user data synchronization
- Handled by the `dataporten` application

### Async Support

The platform uses **Django Channels** and **Daphne** to support asynchronous operations (WebSocket connections, async email sending, background tasks).

---

## Applications Guide

The project is organized into **15 Django applications**, each responsible for a distinct feature or utility:

### Core Business Logic

#### [**make_queue**](web/src/make_queue/) - Machine Reservations & Training
**The most complex application - the heart of the makerspace operations**

**Responsibilities**:
- Manage physical machines (3D printers, CNC, laser cutters, etc.)
- Track machine availability with time-based reservation rules
- Manage user bookings and quotas
- Track training courses and prerequisites
- Control machine access based on course completion

**Key Concepts**:
- `MachineType`: Categories (3D Printer, CNC, Laser, etc.)
- `Machine`: Individual machine instances
- `Reservation`: User bookings with time slots
- `Quota`: User limits per machine type
- `Printer3DCourse`: Training enrollment tracking
- `ReservationRule`: Time-based availability rules

**Who needs this**: Anyone working on reservations, machine management, or course tracking.

---

#### [**internal**](web/src/internal/) - Member Management & Internal Tools
**Manages MAKE's organizational structure and member data**

**Responsibilities**:
- Maintain member profiles with contact information
- Manage committee structure and hierarchies
- Track system access logs
- Store shared credentials and quotes
- Control member permissions and roles

**Key Concepts**:
- `Member`: Extended user profile with MAKE-specific fields
- `SystemAccess`: Access logging for audit trails
- `Secret`: Credential storage for internal systems
- `Quote`: Messages/sayings database

**Who needs this**: Anyone working on member management, permissions, or organizational tools.

---

#### [**news**](web/src/news/) - Articles & Events
**Publishes content and manages events**

**Responsibilities**:
- Publish news articles
- Create and manage events with ticketing
- Track event attendance
- Control visibility based on user permissions
- Support multilingual content

**Key Concepts**:
- `Article`: Blog posts and news
- `Event`: Ticketed events with capacity limits
- `TimePlace`: Event scheduling and location info
- `EventTicket`: User event attendance tracking

**Who needs this**: Content managers, developers working on public-facing features.

---

### Secondary Features

#### [**checkin**](web/src/checkin/) - User Presence & Skills
**Tracks who's at the makerspace and their skills**

**Responsibilities**:
- Track real-time user presence (check-ins)
- Manage skills and expertise levels
- Capture user photos for check-in system
- Log registration activities

**Key Concepts**:
- `Skill`: Available skills/expertise categories
- `UserSkill`: Maps users to skills with proficiency
- `Profile`: User presence and profile data
- `RegisterProfile`: Registration history

**Who needs this**: Developers working on access control, skills tracking, or check-in interfaces.

---

#### [**groups**](web/src/groups/) - Organizational Hierarchy
**Manages permissions and committee structure**

**Responsibilities**:
- Extend Django's default group system
- Implement hierarchical permission inheritance
- Manage committee memberships
- Cascade permission changes through organizational structure

**Key Concepts**:
- `InheritanceGroup`: Groups with parent-child relationships
- Automatic permission propagation to child groups

**Who needs this**: Anyone working on permissions, organizational structure, or access control.

---

#### [**docs**](web/src/docs/) - Documentation System
**Internal version-controlled wiki**

**Responsibilities**:
- Host internal documentation pages
- Track content versions and edit history
- Manage page permissions
- Serve via dedicated subdomain

**Key Concepts**:
- `Page`: Documentation page container
- `Content`: Versioned page content with history

**Who needs this**: Developers working on documentation infrastructure or knowledge management.

---

#### [**contentbox**](web/src/contentbox/) - Editable Content Blocks
**Flexible content sections scattered across the site**

**Responsibilities**:
- Allow non-developers to edit specific site sections
- Provide rich-text editing with image support
- Control edit permissions per content block
- Track changes via history

**Key Concepts**:
- `ContentBox`: Editable content sections identified by URL name

**Who needs this**: Anyone adding editable content areas to pages.

---

#### [**faq**](web/src/faq/) - Knowledge Base
**Searchable Q&A system**

**Responsibilities**:
- Organize frequently asked questions
- Support multilingual content
- Provide categorization and search
- Track content changes

**Key Concepts**:
- `Category`: FAQ categories (hierarchical)
- `Question`: Q&A entries with rich text

**Who needs this**: Content managers and knowledge base maintainers.

---

#### [**announcements**](web/src/announcements/) - Notifications
**Sitewide alerts and messages**

**Responsibilities**:
- Display time-limited announcements
- Target specific pages or all pages
- Support different severity levels (info, warning, critical)
- Allow rich-text formatting

**Key Concepts**:
- `Announcement`: Time-based notifications with optional links

**Who needs this**: Site administrators and content managers.

---

#### [**makerspace**](web/src/makerspace/) - Equipment Catalog
**Display and document equipment**

**Responsibilities**:
- Show available equipment in the makerspace
- Support equipment descriptions with images
- Provide prioritized listing
- Track equipment history

**Key Concepts**:
- `Equipment`: Equipment entries with rich descriptions

**Who needs this**: Content managers creating equipment documentation.

---

### Infrastructure & Utilities

#### [**dataporten**](web/src/dataporten/) - Authentication
**Handles NTNU single sign-on**

**Responsibilities**:
- Integrate OpenID Connect with Feide
- Fetch user data from LDAP
- Manage secure login/logout
- Handle ID token validation

**Integration Points**: Every page that requires authentication

**Who needs this**: Developers working on authentication, user data syncing, or login flows.

---

#### [**users**](web/src/users/) - User Model Extension
**Extended Django user model**

**Responsibilities**:
- Extend Django's User model with MAKE-specific fields
- Store card numbers for access control
- Provide helper methods for permissions
- Track LDAP-synced names

**Key Concepts**:
- `User`: Extended AbstractUser with extra fields

**Who needs this**: Developers working on user-related features throughout the app.

---

#### [**card**](web/src/card/) - Card Number Handling
**Utility for RFID card management**

**Responsibilities**:
- Validate card number formats
- Convert between card formats
- Provide reusable card number field type

**Integration Points**: `checkin`, `users`, `make_queue` applications use this

**Who needs this**: Developers working on access control or card reader integration.

---

#### [**mail**](web/src/mail/) - Email Operations
**Async email sending and templating**

**Responsibilities**:
- Send templated emails asynchronously
- Handle batch email operations
- Integrate with Channels for async tasks

**Integration Points**: Course confirmations, event notifications, system alerts

**Who needs this**: Developers adding email notifications to features.

---

#### [**util**](web/src/util/) - Shared Utilities
**Common helpers and reusable components**

**Provides**:
- Custom field types (CompressedImageField)
- Custom form fields
- Validation functions
- Permission helpers
- URL utilities
- View base classes
- File storage backends

**Who needs this**: Every developer - refer to this for reusable components.

---

## Technology Stack

### Framework & Core
- **Django 5.0.2** for web framework and ORM
- **Python 3.11** as runtime
- **SQLite** for development (PostgreSQL recommended for production)

### Async & Real-time
- **Django Channels**: WebSocket and async support
- **Daphne**: ASGI server

### Frontend & Form Handling
- **Django Templates**: Server-side HTML rendering
- **CKEditor**: Rich-text editing for model fields
- **Bootstrap**: Frontend styling (likely)

### Internationalization
- **Django i18n**: Multi-language support
- Custom multilingual fields for Norwegian/English content

### Authentication
- **django-social-auth**: OpenID Connect integration
- **Feide/Dataporten**: NTNU single sign-on
- **LDAP**: User data synchronization

### Database & History
- **django-simple-history**: Audit trails for model changes
- Multi-database support via Django settings

### Admin & Management
- **Django Admin**: Custom extended admin interface
- **django-constance**: Configuration management
- **django-hosts**: Multi-subdomain support

### Additional Features
- **Sorl Thumbnail**: Image thumbnail generation
- **django-phonenumber-field**: Phone number validation
- **phonenumbers**: International phone support

---

## How Components Interact

### Common Workflows

#### User Login & Profile Setup
1. User visits site
2. `dataporten` app redirects to NTNU Feide
3. LDAP pulls user data (name, email, department)
4. `users.User` record created/updated
5. `internal.Member` profile auto-created

#### Machine Reservation
1. User navigates to reservation page (`make_queue`)
2. `make_queue.Machine` list displayed based on `ReservationRule`
3. User selects time slot
4. `make_queue.Quota` check validates user limits
5. `make_queue.Printer3DCourse` checked for prerequisites
6. If incomplete, course signup presented
7. `mail` app sends confirmation email

#### Check-in Process
1. RFID card scanned via reader
2. `card` app validates number
3. `checkin.Profile` updated with current timestamp
4. `checkin.UserSkill` displayed on profile
5. `internal.SystemAccess` log created

#### Event Registration
1. User finds event on `news.Event` page
2. Selects ticket and language preference
3. `news.EventTicket` created
4. `mail` sends ticket confirmation
5. Event management dashboard tracks `news.TimePlace` capacity

### Permission Flow
1. `groups.InheritanceGroup` defines committee membership
2. Permissions assigned at group level
3. Hierarchy automatically cascades permissions
4. `users.User.has_any_permissions_for()` checks access
5. Views use `@permission_required` decorators

---

## Getting Started for Developers

### Understanding the Codebase

1. **Start here for orientation**:
   - Read [README.md](README.md) for development setup
   - Read [CONTRIBUTING.md](CONTRIBUTING.md) for code standards
   - Review [CHANGELOG.md](CHANGELOG.md) for recent changes

2. **Learn the structure**:
   - Each app has `models.py`, `views.py`, `urls.py`, `admin.py`
   - Forms live in `forms.py` for views that need validation
   - Templates organized by app in `templates/<app_name>/`
   - Tests in `tests/` directory per app

3. **Identify your component**:
   - Use this guide to find the relevant application
   - Review the app's `models.py` to understand data structure
   - Check `views.py` for business logic
   - Look at `urls.py` to see available endpoints

### Adding a New Feature

1. **Belongs to existing app?** Add to that app's models/views/templates
2. **New concept?** Create a new Django app:
   ```bash
   python manage.py startapp feature_name src/feature_name
   ```
3. **Register in settings.py**: Add to `INSTALLED_APPS`
4. **Create models, views, forms** following the pattern of existing apps
5. **Add tests**: Put in `tests/` directory
6. **Document**: Add docstrings and update this guide

### Common Tasks

| Task | Find Code In |
|------|-------------|
| Add a new machine | `make_queue/admin.py`, `make_queue/models/machine.py` |
| Create a new news article | `news/views.py`, `news/models.py` |
| Add member permission | `groups/models.py`, `internal/admin.py` |
| Edit sitewide content | `contentbox/admin.py` |
| Change user profile fields | `users/models.py` or `internal/models/member.py` |
| Add authentication logic | `dataporten/` |
| Send an email | `mail/email.py` |
| Create a database migration | `python manage.py makemigrations` |

### Development Workflow

1. **Create a feature branch** (see CONTRIBUTING.md)
2. **Write tests first** for new functionality
3. **Implement feature** in appropriate app
4. **Run migrations** if models changed: `python manage.py migrate`
5. **Test manually** via Django admin or frontend
6. **Verify admin interface** works correctly
7. **Submit PR** with description of changes

### Debugging Tips

- Use **Django Admin** (`/admin/`) to inspect model data
- Use **Django Debug Toolbar** to profile queries
- Add `print()` or use Python debugger: `import pdb; pdb.set_trace()`
- Check **logs** for email failures and async tasks
- Review **model history** via `django-simple-history` (look for `History*` models in admin)

---

## Recommended Reading Order

1. This document (you are here!)
2. [README.md](README.md) - Setup and development environment
3. [CONTRIBUTING.md](CONTRIBUTING.md) - Code style and conventions
4. The application that matches your task (see Applications Guide)
5. Existing code in that application that's similar to your task
6. Tests in that application to learn the expected behavior

---

## Key Takeaways

- **Each Django app is self-contained** but can depend on others
- **Core feature is machine reservations** (`make_queue`) - most complex
- **User management splits across three apps**: `users` (auth), `internal` (member data), `checkin` (skills)
- **Permissions managed hierarchically** via `groups`
- **Multilingual throughout** - assume all text content has translations
- **History tracking on important models** - reviewable in admin
- **Two API layers**: admin-only and public reservation API
- **Multiple subdomains** - check `hosts.py` when adding new sections

---

## Questions or Need Help?

- Check existing code in the related application
- Look for similar features and follow their patterns
- Ask the team in code review or development channels
- Update this document if you discover important details!
