
-- show DATABASES;
-- create database IMDB;
-- use imdb;
-- show TABLES;
/*CREATE TABLE movies (
    movie_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    release_year YEAR,
    duration INT, -- in minutes
    language VARCHAR(50)
);*/
/*CREATE TABLE persons (
    person_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    birth_date DATE
);*/
/*CREATE TABLE ROLES (
   role_id INT AUTO_INCREMENT PRIMARY KEY,
   role_name VARCHAR(50) UNIQUE
);*/
/*CREATE TABLE movie_person (
    movie_id INT,
    person_id INT,
    role_id INT,
    character_name VARCHAR(255),

    PRIMARY KEY (movie_id, person_id, role_id),

    FOREIGN KEY (movie_id) REFERENCES movies(movie_id),
    FOREIGN KEY (person_id) REFERENCES persons(person_id),
    FOREIGN KEY (role_id) REFERENCES roles(role_id)
);*/
/*CREATE TABLE genres (
    genre_id INT AUTO_INCREMENT PRIMARY KEY,
    genre_name VARCHAR(100) UNIQUE
);*/
/*CREATE TABLE movie_genres (
    movie_id INT,
    genre_id INT,

    PRIMARY KEY (movie_id, genre_id),

    FOREIGN KEY (movie_id) REFERENCES movies(movie_id),
    FOREIGN KEY (genre_id) REFERENCES genres(genre_id)
);*/
/*CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) UNIQUE,
    email VARCHAR(255)
);*/
/*CREATE TABLE ratings (
    rating_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    movie_id INT,
    rating DECIMAL(2,1), -- e.g. 8.5
    review TEXT,

    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (movie_id) REFERENCES movies(movie_id)
);*/
/*INSERT INTO movies (title, release_year, duration, language)
VALUES ('Inception', 2010, 148, 'English');

INSERT INTO persons (name) VALUES ('Leonardo DiCaprio');

INSERT INTO roles (role_name) VALUES ('Actor');

INSERT INTO movie_person (movie_id, person_id, role_id, character_name)
VALUES (1, 1, 1, 'Cobb');
-- SHOW CREATE TABLE movie_person;*/
-- SELECT * FROM movies;
-- SELECT * FROM persons;
-- SELECT * FROM movie_person;
/*SELECT 
    m.title,
    p.name,
    r.role_name,
    mp.character_name
FROM movie_person mp
JOIN movies m ON mp.movie_id = m.movie_id
JOIN persons p ON mp.person_id = p.person_id
JOIN roles r ON mp.role_id = r.role_id;*/
/*INSERT INTO users (username) VALUES ('vimal');

INSERT INTO ratings (user_id, movie_id, rating)
VALUES (1, 1, 9.0);

SELECT * FROM ratings;*/
/*CREATE TABLE media (
    media_id INT AUTO_INCREMENT PRIMARY KEY,
    movie_id INT,
    media_type ENUM('image', 'video'),
    media_url VARCHAR(500),
    
    FOREIGN KEY (movie_id) REFERENCES movies(movie_id) ON DELETE CASCADE
);*/
-- show TABLES;
/*INSERT INTO media (movie_id, media_type, media_url)
VALUES 
(1, 'image', 'inception_poster.jpg'),
(1, 'video', 'inception_trailer.mp4');*/
/*CREATE TABLE skills (
    skill_id INT AUTO_INCREMENT PRIMARY KEY,
    skill_name VARCHAR(100) UNIQUE
);

CREATE TABLE person_skills (
    person_id INT,
    skill_id INT,

    PRIMARY KEY (person_id, skill_id),

    FOREIGN KEY (person_id) REFERENCES persons(person_id) ON DELETE CASCADE,
    FOREIGN KEY (skill_id) REFERENCES skills(skill_id) ON DELETE CASCADE
);*/
/*INSERT INTO skills (skill_name) VALUES ('Acting'), ('Singing');   #

INSERT INTO person_skills (person_id, skill_id)
VALUES (1, 1), (1, 2);*/
/*SELECT 
    m.title,
    me.media_type,# multiple media
    me.media_url
FROM media me
JOIN movies m ON me.movie_id = m.movie_id;*/
/*SELECT 
    p.name,
    s.skill_name
FROM person_skills ps
JOIN persons p ON ps.person_id = p.person_id
JOIN skills s ON ps.skill_id = s.skill_id;               # multiple skills)
/*SELECT 
    p.name,                                                # Multiple roles
    s.skill_name
FROM person_skills ps
JOIN persons p ON ps.person_id = p.person_id
JOIN skills s ON ps.skill_id = s.skill_id;*/

/*SELECT 
    m.title,                                              # multiple roles in single movie
    p.name,
    r.role_name,
    mp.character_name
FROM movie_person mp
JOIN movies m ON mp.movie_id = m.movie_id
JOIN persons p ON mp.person_id = p.person_id
JOIN roles r ON mp.role_id = r.role_id
ORDER BY m.title, p.name;*/
