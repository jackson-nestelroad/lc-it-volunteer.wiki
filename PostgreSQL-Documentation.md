## PostgreSQL Documentation
This application's PostgreSQL database is found within Google Cloud SQL.

### Tables
#### volunteers
```
CREATE TABLE volunteers(
    vol_id serial PRIMARY KEY,
    first_name VARCHAR(255) NOT NULL,
    last_name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(255) NOT NULL,
    team integer NOT NULL,
    campus VARCHAR(255) NOT NULL,
    active boolean NOT NULL
);
```
#### teams
```
CREATE TABLE teams(
    team_id integer UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL
)

INSERT INTO teams(team_id, name)
VALUES
    (1, 'Hardware'),
    (2, 'Software'),
    (3, 'Database'),
    (4, 'Project'),
    (5, 'Admin'),
    (6, 'Develop'),
    (7, 'Social');
```
#### logs
```
CREATE TABLE logs(
    date DATE NOT NULL,
    vol_id integer NOT NULL,
    team_id integer NOT NULL,
    hours integer NOT NULL,
    staff VARCHAR(255),
    notes TEXT
);
```

### Extra Queries
These queries are not featured within the application, but they may be useful for changing volunteer information within the database.

#### Update Campus
```
UPDATE volunteers
SET campus = 'OKC'
WHERE first_name = 'First'
AND last_name = 'Last'
AND email = 'my@email.com'
RETURNING campus, email, first_name, last_name;
```
#### Update Email
```
UPDATE volunteers
SET email = 'new@email.com'
WHERE first_name = 'First'
AND last_name = 'Last'
AND email = 'old@email.com'
RETURNING email, first_name, last_name;
```
#### Update Last Name
```
UPDATE volunteers
SET last_name = 'New Last'
WHERE first_name = 'First'
AND email = 'email@email.com';
RETURNING first_name, last_name, email;
```
