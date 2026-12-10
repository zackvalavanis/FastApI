# FastApI

## Create Virtual Environment In Bash

- Create a virtual environment and activate it
```bash
python3 -m venv venv  # Creates virtual environment
source venv/bin/activate #activates that virtual environment
```
## Installations
- FastAPI -
  - Web framework. This defines your API routes (like /users) and handles requests and responses. It also generates Interactive API docs at /docs automatically.
 
- uvicorn
  - The server that runs on your FastAPI app. FastAPI is the code, and uvicorn listens for incoming requests and passes them to it.

- sqlalchemy
  - The ORM (Object Relational Mapper). It lets you work with database tables as python classes (like User) instead of writing raw SQL.
 
- pydantic
  - Data validation. It defines the shape of the data coming in and going out of your API(your schemas) and rejects bad input, like an invalid email. The [Email] extra adds EmailStr support.
 
- passlib bcyrpt
  - Password hashing. It turns a plain password into a secure hash before you save it, so real passwords never sit in your database. 

```bash
pip install fastapi "uvicorn[standard]" sqlalchemy "pydantic[email]" passlib[bcrypt]
pip freeze > requirements.txt
```

## Start the Sever
```bash
uvicorn app.main:app --reload
```

## Create Your Files
- Sample backend structure

```
sample-backend/
├── app/
│   ├── __init__.py
│   ├── main.py              # App entry point, creates FastAPI app and includes routers
│   ├── database.py          # Database connection, engine, and session setup
│   ├── security.py          # Password hashing and verification
│   │
│   ├── models/              # SQLAlchemy models (database tables)
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── product.py
│   │   └── order.py
│   │
│   ├── schemas/             # Pydantic schemas (request/response shapes)
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── product.py
│   │   └── order.py
│   │
│   └── routers/             # API endpoints grouped by resource
│       ├── __init__.py
│       ├── users.py
│       ├── products.py
│       └── orders.py
│
├── venv/                    # Virtual environment (not committed)
├── .gitignore
├── requirements.txt
└── README.md
```

## Config
- Setup your config file, this file carries your settings essentially
- BaseSettings
  - A base class for your apps config. You define settings as typed fields and it fills them in automatically from environment variables or a .env file. Secrets like your DB password stay out of your code.
 
- SettingsConfigDict
  - Configures how BaseSettings loads those values, such as which .env file to read, whether variable names are case sensitive, and whether to ignore extra variables. 

- CORS_ORIGINS
  - A list of frontend URL's that are allowed to call this API from a browser. Requests from any other site get blocked.

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

CORS_ORIGINS = [
  "https://localhost:5171"
]

class Settings(BaseSettings):
  DATABASE_URL: str
  SECRET_KEY: str
  ALGORITHM: str = "HS256"
  ACCESS_TOKEN_EXPIRY: int = 30
  # Any additional settings from your .env file here

  model_config = SettingsConfigDict(env_file=".env")
```

## Main
```python


```



## Models







## Schemas







## Routers

