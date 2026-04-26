# Sorting Methods Explorer

This repository is a small educational project focused on classic sorting algorithms and data handling in Python. The application loads satellite image records from a SQLite database, shuffles them, and then sorts them again using different algorithms while displaying the results in a graphical interface.

It was built to practice core programming concepts and to demonstrate how algorithms, databases, file handling, and UI development can work together in a single project.

## What the project does

- Reads satellite image records stored in a SQLite database.
- Displays the images in a grid-based interface built with **Flet**.
- Randomizes the image order and sorts it again using:
  - **Bubble Sort**
  - **Insertion Sort**
  - **Merge Sort**
  - **Quick Sort**
- Shows execution time for each sorting action.
- Includes utility scripts to:
  - download satellite imagery from the **NASA Earth Imagery API**,
  - split an image into a grid of smaller pieces,
  - store image data in a database for later use.

## Technologies used

- **Python** — main language of the project
- **Flet** — desktop/web UI framework
- **SQLite** — lightweight relational database
- **NumPy** — array manipulation
- **Pillow (PIL)** — image processing
- **Requests** — HTTP requests to external APIs
- **time / timeit / tempfile / random** — timing, temporary files, and shuffling support

## Skills demonstrated

This project highlights practical knowledge in:

- algorithm implementation and comparison
- data structure handling with lists and matrices
- database integration with SQLite
- API consumption and data persistence
- image processing and binary file storage
- modular Python code organization
- user interface development
- basic performance measurement and profiling

## Project structure

- `main.py` — launches the Flet interface and connects the sorting logic to the UI
- `algoritmos/Ordenadores.py` — sorting algorithm implementations
- `algoritmos/manipulador.py` — helper functions for shuffling and timing
- `getdados.py` — downloads and stores satellite images from NASA
- `RECORTAIMG.py` — splits an image into a 10x10 grid and stores the pieces in a database
- `Satelite.db` — SQLite database used by the application

## How it works

The application starts by reading all image records from the database. After that, the records can be shuffled and sorted again with the algorithm selected in the interface. Each sorting action updates the gallery and logs the execution time, making it easy to compare the behavior of different approaches.

## Notes

- The NASA API key must be configured before running the data download script.
- This repository is intended for study and algorithm practice, not for production use.

## Author

Developed as an academic and technical exercise to strengthen Python, algorithms, and software organization skills.
