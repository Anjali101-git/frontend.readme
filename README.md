# 🎬 Movie Website Frontend

This is the frontend of the Movie Website application.
It provides a user interface to view, add, edit, and delete movies.

### 🔧 Technologies Used

* HTML
* CSS
* JavaScript 
* Fetch API

### 🎯 Purpose

The goal of this frontend is to allow users to interact with the movie database through a clean and simple interface.

---

## 📚 Table of Contents

* Installation & Setup
* Usage Instructions
* API Integration
* Contributing
* License

---

## ⚙️ Installation & Setup


* Node.js installed
* Web browser (Chrome, Edge, etc.)

### Steps

```bash
git clone https://github.com/yourusername/movie-site.git
cd movie-site
npm install
node server.js
```

Then open:

```
http://localhost:3000
```

---

## 🚀 Usage Instructions


* View all movies
* Add new movies
* Edit existing movies
* Delete movies

### How to Use

1. Navigate using the top menu
2. Add movie using form
3. View movie list
4. Edit or delete as needed

### Screenshot

<img src="images/screenshot.png" width="500">

---

## 🔗 API Integration

The frontend communicates with the backend using Fetch API.

### Base URL

```
http://localhost:3000/api/movies
```

### Example Request

```javascript
fetch("/api/movies")
  .then(res => res.json())
  .then(data => console.log(data));
```

---


### Steps to Contribute

1. Fork the repository
2. Create a new branch
3. Make your changes
4. Submit a pull request

### Coding Standards

* Use clean and readable code
* Follow consistent naming conventions
* Comment important logic

---

## 📄 License

This project is licensed under the MIT License.
