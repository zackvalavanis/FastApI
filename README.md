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


## Database
- The database links your database to the application, whether that be postgresql or anything else.

- Create Engine
  - This creates the link to Postgres itself. It uses the database url to link the two. 

- Declarative Base
  - Parent class your Base inherits from, and its what makes base the model registry. 

- Session Maker
  - This is the factory that produces sessions. Set up once with your settings.
  - Autoflush - Does not send pending changes to the database without committing them.
  - Autodelete - 

- Session
  - What session maker produces. It is a single workspace for  one unit of work. it tracks the objects you add or change and commit writes them all in one transaction. 

- Get DB
  - Opens a new session, yields it to the route. And the finally block closes it after the request finishes. Even if an error happened. Each request gets its own session.
 

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import declarative_base, sessionmaker

from app.config import settings

engine = create_engine(settings.DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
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
- Setup your main file
- This file is the central brain behind your backend.

FastAPI
  - Creates our Application Object, my API. It is empty to start and then we attach (register) everything to it such as middleware, routes, etc..

CORSMiddleware
  - Middleware Runs once on every request on the way in and once on the way out. 
    - Request --> Middleware --> Your Route --> Middleware --> Response
  - CORS
    - Protects the user in the browser. The browser enforces it.
    - CORSMiddleware adds headers to every response listing which origins the browser should allow to read them. 

CORS_ORIGINS
  - The list of frontend origins passed to CORSMiddleware. The browser only lets pages from these origins read our responses. 

Base 
  - Base is a registry of every model that inherits from it. Create_all reads Base.metadata to know what tables to build. 

Engine
  - Engine links the database to our backend. Its built from our DATABASE_URL.
  - The engine uses Psycopg to talk with postgres.
  - It doesn't connect when created. It opens connections from a pool only when something needs the database, like a query to create something for example. 


```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.config import CORS_ORIGINS
from app.database import Base, engine

app = FastAPI()

app.add_middleware(
    CORSMiddleware, allow_origins=CORS_ORIGINS, allow_methods=["*"], allow_headers=["*"]
)

Base.metadata.create_all(bind=engine)


@app.get("/health")
async def get_health():
    return {"state": "OK"}

```

## Models







## Schemas







## Routers

