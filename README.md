# MasjidConnect: Masjid Event & Class Management System

**Course:** BIIT 2305 Web Application Development
**Framework:** Laravel (Model-View-Controller)
**Topic Area:** Islamic Da'wah

---

## a) Group Members

| No. | Name | Matric No. |
|-----|------|-----------|
| 1 | Muhammad Fahim Bin Fauzan | 2514765 |
| 2 | Muhammad Afiq Haikal Bin Zuhaimi | 2515423 |
| 3 | Muhammad Iman Daniel Bin Abu Daud | 2428917 |
| 4 | Muhammad Hafiz Bin Abd Razak | 2517103 |

## b) Project Title

**MasjidConnect: A Laravel-Based Masjid Event & Class Management System**

## c) Introduction

Masjids are centres of worship, learning, and community activity. Many masjids announce their talks, classes, and programmes through WhatsApp groups, printed posters, or social media, which makes information scattered, easy to miss, and hard to manage. Registration for limited-capacity programmes is often done manually, and organisers have no clear record of attendance.

MasjidConnect is a web application developed with Laravel that gives masjid committees a single place to publish and manage events and classes, while giving community members an easy way to browse schedules and register online. The system uses Laravel's MVC architecture, Eloquent ORM, Blade templates, routing, and authentication, and implements full CRUD operations.

All content and features of the system are Shariah-compliant and aimed at spreading beneficial knowledge and strengthening the community.

## d) Objectives

1. To develop a centralised web application for managing masjid events, talks, and classes.
2. To allow community members to view upcoming programmes and register online.
3. To provide masjid administrators with tools to create, update, and delete events and categories, and to monitor registrations.
4. To apply Laravel MVC, routing, Eloquent models, Blade views, and user authentication in a working project.
5. To support da'wah by sharing media such as posters, talk recordings, and videos.

## e) Features and Functionalities

### User Roles

| Role | Description |
|------|-------------|
| **Admin** | Masjid committee member who manages all content |
| **Member** | Registered user who browses and registers for events |
| **Guest** | Visitor who can view public event listings only |

### Core Features

**1. User Authentication**
- Register, log in, and log out
- Role-based access (admin vs member)
- Profile page for members

**2. Event & Class Management (CRUD, Admin)**
- Create, view, edit, and delete events or classes
- Fields: title, description, speaker, date, time, venue, capacity, poster image
- Assign each event to a category

**3. Category Management (CRUD, Admin)**
- Manage categories such as Tafsir, Fiqh, Seerah, Youth Programme, Community Service, Qur'an Class

**4. Event Registration (Member)**
- Register for an event and cancel a registration
- Automatic capacity check
- View "My Registrations" page

**5. Registration Monitoring (Admin)**
- View the list of attendees per event
- Update attendance status

**6. Browse & Search**
- Public list of upcoming events
- Filter by category and search by title or speaker

**7. Media Support**
- Event posters (images)
- Embedded video or audio of past talks
- Interactive elements such as registration forms and filters

**8. Navigation**
- Navigation bar with links to Home, Events, Categories, My Registrations, Login/Register, and Admin Dashboard
- Responsive layout and consistent colour scheme

### Laravel Components Used

| Component | Implementation |
|-----------|----------------|
| Routes | `web.php` resource routes for events, categories, and registrations |
| Controllers | `EventController`, `CategoryController`, `RegistrationController`, `DashboardController` |
| Models | `User`, `Event`, `Category`, `Registration` |
| Views | Blade templates with a shared layout |
| Authentication | Laravel Breeze or Laravel UI |
| Database | MySQL with migrations and seeders |

## f) Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS {
        bigint id PK
        string name
        string email
        string password
        string role
        timestamp created_at
        timestamp updated_at
    }
    CATEGORIES {
        bigint id PK
        string name
        text description
        timestamp created_at
        timestamp updated_at
    }
    EVENTS {
        bigint id PK
        bigint category_id FK
        bigint user_id FK
        string title
        text description
        string speaker
        date event_date
        time event_time
        string venue
        int capacity
        string poster
        string media_url
        timestamp created_at
        timestamp updated_at
    }
    REGISTRATIONS {
        bigint id PK
        bigint user_id FK
        bigint event_id FK
        string status
        timestamp created_at
        timestamp updated_at
    }

    CATEGORIES ||--o{ EVENTS : "classifies"
    USERS ||--o{ EVENTS : "creates"
    USERS ||--o{ REGISTRATIONS : "makes"
    EVENTS ||--o{ REGISTRATIONS : "receives"
```

**Relationships**
- One category has many events; each event belongs to one category.
- One user (admin) creates many events.
- One user (member) makes many registrations.
- One event receives many registrations.
- `users` and `events` have a many-to-many relationship through `registrations`.

## g) Sequence Diagram

The diagram below shows a member registering for an event.

```mermaid
sequenceDiagram
    actor M as Member
    participant B as Browser (Blade View)
    participant R as Routes (web.php)
    participant C as RegistrationController
    participant E as Event Model
    participant G as Registration Model
    participant D as Database

    M->>B: Open event details page
    B->>R: GET /events/{id}
    R->>C: show(id)
    C->>E: find(id)
    E->>D: SELECT event
    D-->>E: Event data
    E-->>C: Event
    C-->>B: Render event details
    B-->>M: Display event and Register button

    M->>B: Click "Register"
    B->>R: POST /events/{id}/register
    R->>C: store(request, id)
    C->>C: Check user is authenticated
    C->>G: Check existing registration and capacity
    G->>D: SELECT registrations
    D-->>G: Result
    alt Capacity available and not yet registered
        C->>G: create(user_id, event_id)
        G->>D: INSERT registration
        D-->>G: Saved
        C-->>B: Redirect with success message
        B-->>M: "Registration successful"
    else Event full or already registered
        C-->>B: Redirect with error message
        B-->>M: Show error
    end
```

## h) References

- Laravel. (n.d.). *Laravel documentation*. https://laravel.com/docs
- GitHub. (n.d.). *Basic writing and formatting syntax*. https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax
- Mermaid. (n.d.). *Mermaid documentation*. https://mermaid.js.org
- BIIT 2305 class handouts, International Islamic University Malaysia.
