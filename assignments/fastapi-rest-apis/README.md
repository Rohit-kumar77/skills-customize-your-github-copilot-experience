# 📘 Assignment: FastAPI REST APIs

## 🎯 Objective

Build a REST API using the FastAPI framework. Students will define routes, handle request and response data, and organize API logic in Python.

## 📝 Tasks

### 🛠️ Create API Endpoints

#### Description
Create a FastAPI application with multiple endpoints that support creating, reading, updating, and deleting resources.

#### Requirements
Completed program should:

- Use FastAPI to define routes for `GET`, `POST`, `PUT`, and `DELETE`
- Return JSON responses for all endpoints
- Validate incoming request data using Pydantic models
- Store data in a simple in-memory list or dictionary
- Include clear success and error responses

### 🛠️ Add API Validation and Documentation

#### Description
Enhance the FastAPI app with request validation and make sure the API is documented through the automatically generated docs.

#### Requirements
Completed program should:

- Define request and response models with Pydantic
- Validate required fields and data types for POST/PUT requests
- Use path and query parameters for retrieving specific resources
- Be accessible through FastAPI docs at `/docs`
- Include helpful response messages for invalid input