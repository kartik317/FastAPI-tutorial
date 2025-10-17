# Task Manager API - Complete Documentation

## Overview

This is a REST API built with FastAPI that manages tasks. It provides full CRUD (Create, Read, Update, Delete) functionality for task management with in-memory storage.

## Technologies Used

- **FastAPI**: Modern Python web framework for building APIs
- **Pydantic**: Data validation using Python type hints
- **UUID**: Unique identifier generation for tasks
- **Uvicorn**: ASGI server for running the application

## Code Structure Breakdown

### 1. Imports and App Initialization

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import List, Optional
from uuid import UUID, uuid4

app = FastAPI()
```

- **FastAPI**: Main framework class
- **HTTPException**: Used to return HTTP error responses
- **BaseModel**: Pydantic base class for data validation
- **List, Optional**: Type hints for better code clarity
- **UUID, uuid4**: For generating and handling unique identifiers

### 2. Task Model Definition

```python
class Task(BaseModel):
    id: Optional[UUID] = None
    title: str
    description: Optional[str] = None
    completed: bool = False
```

**Task Model Fields:**
- `id`: Unique identifier (auto-generated, optional in request)
- `title`: Task name (required)
- `description`: Task details (optional)
- `completed`: Task status (defaults to False)

Pydantic automatically validates incoming data against these types.

### 3. Data Storage

```python
tasks = []
```

Simple in-memory list to store tasks. **Note**: Data is lost when the server restarts.

### 4. API Endpoints

#### Root Endpoint
```python
@app.get("/")
def read_root():
    return {"message": "Welcome to the Task Manager API"}
```
- **Purpose**: Welcome message to verify API is running
- **Method**: GET
- **URL**: `/`

#### Create Task
```python
@app.post("/tasks/", response_model=Task)
def create_task(task: Task):
    task.id = uuid4()
    tasks.append(task)
    return task
```
- **Purpose**: Create a new task
- **Method**: POST
- **URL**: `/tasks/`
- **Process**: Generates a unique UUID, adds task to list, returns created task

#### Get All Tasks
```python
@app.get("/tasks/", response_model=List[Task])
def read_tasks():
    return tasks
```
- **Purpose**: Retrieve all tasks
- **Method**: GET
- **URL**: `/tasks/`
- **Returns**: List of all tasks

#### Get Single Task
```python
@app.get("/tasks/{task_id}", response_model=Task)
def read_task(task_id: UUID):
    for task in tasks:
        if task.id == task_id:
            return task
    raise HTTPException(status_code=404, detail="Task not found")
```
- **Purpose**: Retrieve a specific task by ID
- **Method**: GET
- **URL**: `/tasks/{task_id}`
- **Returns**: Single task or 404 error if not found

#### Update Task
```python
@app.put("/tasks/{task_id}", response_model=Task)
def update_task(task_id: UUID, task_update: Task):
    for index, task in enumerate(tasks):
        if task.id == task_id:
            updated_task = task.model_copy(update=task_update.model_dump(exclude_unset=True))
            tasks[index] = updated_task
            return updated_task
    raise HTTPException(status_code=404, detail="Task not found")
```
- **Purpose**: Update an existing task
- **Method**: PUT
- **URL**: `/tasks/{task_id}`
- **Process**: Finds task by ID, merges updates (only fields provided), returns updated task
- **Note**: `exclude_unset=True` only updates fields that were explicitly provided

#### Delete Task
```python
@app.delete("/tasks/{task_id}", response_model=Task)
def delete_task(task_id: UUID):
    for index, task in enumerate(tasks):
        if task.id == task_id:
            deleted_task = tasks.pop(index)
            return deleted_task
    raise HTTPException(status_code=404, detail="Task not found")
```
- **Purpose**: Delete a task
- **Method**: DELETE
- **URL**: `/tasks/{task_id}`
- **Returns**: Deleted task or 404 error if not found

### 5. Server Startup

```python
if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```
- Runs the server on all network interfaces (`0.0.0.0`) at port 8000
- Only executes when script is run directly (not imported)

## How to Use

### Installation

1. Install required packages:
```bash
pip install fastapi uvicorn pydantic
```

### Running the API

1. Save the code to a file (e.g., `main.py`)
2. Run the server:
```bash
python main.py
```
Or using uvicorn directly:
```bash
uvicorn main:app --reload
```

3. Access the API at `http://localhost:8000`

### Interactive Documentation

FastAPI automatically generates interactive API documentation:
- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

### Example API Calls

#### 1. Create a Task
```bash
curl -X POST "http://localhost:8000/tasks/" \
  -H "Content-Type: application/json" \
  -d '{"title": "Buy groceries", "description": "Milk, bread, eggs"}'
```

**Response:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "title": "Buy groceries",
  "description": "Milk, bread, eggs",
  "completed": false
}
```

#### 2. Get All Tasks
```bash
curl -X GET "http://localhost:8000/tasks/"
```

#### 3. Get Single Task
```bash
curl -X GET "http://localhost:8000/tasks/123e4567-e89b-12d3-a456-426614174000"
```

#### 4. Update a Task
```bash
curl -X PUT "http://localhost:8000/tasks/123e4567-e89b-12d3-a456-426614174000" \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'
```

#### 5. Delete a Task
```bash
curl -X DELETE "http://localhost:8000/tasks/123e4567-e89b-12d3-a456-426614174000"
```

### Using Python Requests

```python
import requests

# Create a task
response = requests.post(
    "http://localhost:8000/tasks/",
    json={"title": "Learn FastAPI", "description": "Complete the tutorial"}
)
task = response.json()
print(task)

# Get all tasks
response = requests.get("http://localhost:8000/tasks/")
tasks = response.json()
print(tasks)

# Update a task
task_id = task["id"]
response = requests.put(
    f"http://localhost:8000/tasks/{task_id}",
    json={"completed": True}
)
updated_task = response.json()
print(updated_task)

# Delete a task
response = requests.delete(f"http://localhost:8000/tasks/{task_id}")
deleted_task = response.json()
print(deleted_task)
```

## Key Features

✅ **Type Safety**: Pydantic validates all input/output data  
✅ **Auto Documentation**: Swagger UI and ReDoc generated automatically  
✅ **UUID Identifiers**: Unique task IDs prevent conflicts  
✅ **RESTful Design**: Standard HTTP methods for CRUD operations  
✅ **Error Handling**: Proper 404 responses for missing tasks  

## Limitations

⚠️ **In-Memory Storage**: All data is lost when server restarts  
⚠️ **No Persistence**: Consider adding a database (SQLite, PostgreSQL, etc.)  
⚠️ **No Authentication**: Anyone can access and modify tasks  
⚠️ **No Pagination**: Large task lists may cause performance issues  

## Improvements for Production

1. **Add Database**: Use SQLAlchemy with PostgreSQL/MySQL
2. **Add Authentication**: Implement JWT tokens or OAuth
3. **Add Pagination**: Limit results for `/tasks/` endpoint
4. **Add Filtering**: Search and filter tasks by status, date, etc.
5. **Add Validation**: More robust input validation
6. **Add Logging**: Track API usage and errors
7. **Add Testing**: Unit and integration tests
8. **Add CORS**: If building a web frontend

## Conclusion

This Task Manager API provides a solid foundation for understanding FastAPI basics. It demonstrates CRUD operations, data validation, and RESTful API design principles. The code is clean, well-structured, and ready to be extended with additional features.