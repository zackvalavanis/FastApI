# FastApI

## First Steps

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

## Main

## Config

## Models




## Schemas


## Routers

