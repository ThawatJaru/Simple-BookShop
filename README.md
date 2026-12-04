# Simple Book Shop
A basic Python application that simulates an online bookstore with a GUI created using QtCreator. This application enables users to browse books, view details, and see images of each book. Book information is stored in a NoSQL database for ease of access and retrieval, making it efficient to manage book data and images.

# Description
Simple Book Shop is a desktop application written in Python that simulates a small online bookstore, branded BOS. A user signs up with a username, password, telephone number and address, then logs in to the book page, where every book in the store appears with its cover image, author and price. A search box filters the shelf by title, and a user can buy a book, which records the purchase, or remove a book they listed. The Add Book screen lets a user sell their own book: they enter its name, author and price, upload a cover picture, and the book is saved to the store. The interface was designed in Qt Designer and runs on PySide6, with book, user and purchase records stored in a MySQL (MariaDB) database. It is a compact example of GUI programming with Qt, database queries from Python and image handling, and makes a good starting point for learning how buyer and seller flows fit together in a store.

# Features
- Sign up and log in with a user account
- Book page with cover images, authors and prices
- Search books by title
- Buy a book or remove one you listed
- Add a book for sale with its own cover picture

# Prerequisites
Python 3.x: Make sure Python is installed on your system.
QtCreator: Used for designing the GUI, with PyQt5 or PySide2 installed for Python integration.
NoSQL Database: Oracle Database or others 
