# Bookstore GUI App

A simple desktop application built with **Python** and **Tkinter** that allows users to **manage a collection of books**. Users can add, search, update, view, and delete book records with ease. All data operations are handled through a modular backend.

---

# Features

- View all book records
- Search books by Title, Author, Year, or ISBN
- Add new book entries
- Update selected entries
- Delete selected entries
- Scrollable list display
- Clean and intuitive GUI using Tkinter

---

# Tech Stack

- **Frontend**: Python Tkinter
- **Backend**: Custom Python module (e.g. using SQLite or file storage)

---

# Project Structure

>Make sure you create the `backend.py` file with the required functions:
> - `view()`
> - `search(title, author, year, isbn)`
> - `insert(title, author, year, isbn)`
> - `update(id, title, author, year, isbn)`
> - `delete(id)`

---

# How to Run

1. **Clone the repository** or download the files.
2. Ensure you have Python installed (Python 3.6+ recommended).
3. Create a `backend.py` file or use your own database logic.
4. Run the GUI:

```bash
python frontend.py


