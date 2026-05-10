# CAT-3-code
CREATE DATABASE JKUAT_Library;
USE JKUAT_Library;

-- Create Students table with Primary Key
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    course VARCHAR(50)
);

-- Create Lecturers table
CREATE TABLE Lecturers (
    staff_id INT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50)
);

-- Insert two records into Students
INSERT INTO Students VALUES (101, 'John Doe', 'Statistics'), (102, 'Jane Smith', 'Computer Science');

-- Insert two records into Lecturers
INSERT INTO Lecturers VALUES (201, 'Dr. Kamau', 'Mathematics'), (202, 'Prof. Omondi', 'Physics');

QN 2:
[
  {
    "sid": "s1",
    "A": "a1",
    "related_R": [{"tid": "t1", "B": "b1"}, {"tid": "t2", "B": "b2"}]
  },
  {
    "sid": "s2",
    "A": "a2",
    "related_R": [{"tid": "t1", "B": "b4"}, {"tid": "t3", "B": "b5"}]
  }
]

SELECT mid, title 
FROM Movies 
WHERE mid NOT IN (SELECT mid FROM HasGenre);
