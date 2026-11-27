# movie-reservation-system
The Backend system for a movie reservation service.
## Database Schema

```mermaid
erDiagram
    USER ||--o{ TICKET : books
    SCREENING ||--o{ TICKET : has
    SEAT ||--o{ TICKET : "reserved in"
    HALL ||--o{ SEAT : contains
    HALL ||--o{ SCREENING : hosts
    MOVIE ||--o{ SCREENING : "shown in"
    MOVIE ||--o{ MOVIE_GENRE : has
    GENRE ||--o{ MOVIE_GENRE : has

    USER {
        bigint id PK
        string email UK
        string password_hash
        string role "USER / ADMIN"
    }
    MOVIE {
        bigint id PK
        string title
        string description
        string poster_url
        int duration_minutes
    }
    GENRE {
        bigint id PK
        string name UK
    }
    MOVIE_GENRE {
        bigint movie_id FK
        bigint genre_id FK
    }
    HALL {
        bigint id PK
        string name
    }
    SEAT {
        bigint id PK
        bigint hall_id FK
        int row_number
        int seat_number
    }
    SCREENING {
        bigint id PK
        bigint hall_id FK
        bigint movie_id FK
        timestamp start_time
        decimal price
    }
    TICKET {
        bigint id PK
        bigint user_id FK
        bigint screening_id FK
        bigint seat_id FK
        decimal price "price at purchase time"
        string status "RESERVED / CANCELLED"
        timestamp created_at
    }
```

### Constraints
- `seat`: unique `(hall_id, row_number, seat_number)`
- `screening`: unique `(hall_id, start_time)`
- `ticket`: unique `(screening_id, seat_id)` where `status = 'RESERVED'` — prevents double booking