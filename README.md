# Blog Site

A Django-powered blogging platform with user authentication, rich text editing, likes/dislikes, and comments.

## Features

- **User Authentication**: Register, login, logout
- **Profile Management**: Custom avatars, about section
- **Rich Text Editor**: CKEditor for creating formatted blog posts
- **Like/Dislike System**: Interact with posts
- **Comments**: Discuss posts with other users
- **Search**: Find posts by title

## Setup

1. Install dependencies:

```sh
pip install -r requirements.txt
```

2. Run migrations:

```sh
python manage.py migrate
```

3. Start the development server:

```sh
python manage.py runserver
```

4. Open http://127.0.0.1:8000 in your browser
