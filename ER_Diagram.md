``` mermaid
erDiagram
    %% Entities
    USER {
        int user_id PK
        string username
        string email
        string password
    }

    MOVIE {
        int movie_id PK
        string title
        int release_year
    }

    REVIEW {
        int review_id PK
        int movie_id FK
        int user_id FK
        string review_text
        datetime created_at
    }

    RATING {
        int rating_id PK
        int movie_id FK
        int user_id FK
        float rating_value
        datetime created_at
    }

    ACTOR {
        int actor_id PK
        string name
        date dob
    }

    DIRECTOR {
        int director_id PK
        string name
        date dob
    }

    GENRE {
        int genre_id PK
        string name
    }

    MOVIE_ACTOR {
        int movie_id FK
        int actor_id FK
    }

    MOVIE_GENRE {
        int movie_id FK
        int genre_id FK
    }

    %% Relationships
    USER ||--o{ REVIEW : "writes"
    MOVIE ||--o{ REVIEW : "has"
    USER ||--o{ RATING : "gives"
    MOVIE ||--o{ RATING : "gets"
    MOVIE ||--|| DIRECTOR : "directed_by"
    MOVIE ||--o{ MOVIE_ACTOR : "has"
    ACTOR ||--o{ MOVIE_ACTOR : "acts_in"
    MOVIE ||--o{ MOVIE_GENRE : "categorized_as"
    GENRE ||--o{ MOVIE_GENRE : "includes"

```
