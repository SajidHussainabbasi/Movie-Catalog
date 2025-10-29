# 🎬 Movie Catalog App (JSON Edition)

## 🧩 Description
A simple **Java console application** that manages and organizes a movie collection using a **JSON file** for data storage instead of a traditional database.  
This project demonstrates how to perform **CRUD operations (Create, Read, Update, Delete)** using **File I/O**, **Gson**, and **Object Mapping** in a modular and maintainable way through **Maven**.

The system allows users to:
- Add new movies
- Delete existing movies
- List all stored movies
- Search movies by genre

All interactions are handled through a **menu-driven console interface**, and all movie data is persisted inside a `movies.json` file.

---

## 💡 Concepts Used
- **File I/O** for reading and writing data to JSON files
- **Gson Library** for converting Java objects to/from JSON
- **Object-Oriented Programming (OOP)** principles for modular design
- **Maven** for project management and dependency handling
- **JSON-based persistence** instead of a database
- Modular design using multiple classes:
    - `Movie.java` – defines the Movie model
    - `MovieService.java` – handles movie operations (add, delete, list, search)
    - `JsonUtil.java` – manages JSON file read/write using Gson
    - `App.java` – provides a menu-driven console interface
- Error handling for invalid input and file-related exceptions

---

## ⚙️ Features
- **Add Movie** – record a new movie with title, year, genre, and rating
- **Delete Movie** – remove a movie from the catalog by title
- **List All Movies** – display all stored movies in a formatted list
- **Search by Genre** – view all movies matching a specific genre
- Menu-driven **console interface** with input validation
- Data persistence using `movies.json` for long-term storage
- Automatically loads and saves all data on each operation

---

## 🧑‍💻 Developed By
**Name:** Sajid Hussain  
**Project:** 🎬 Movie Catalog App   
**Language:** ☕ Java  
**Date:** 28 October 2025  
