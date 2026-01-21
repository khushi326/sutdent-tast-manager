# Cloud-Native Student Task Management System

## Overview
This project is a cloud-native backend system built using Python and AWS concepts.
It allows users to create, view, update, and delete tasks efficiently.

## Tech Stack
- Python
- FastAPI
- AWS Lambda
- API Gateway
- DynamoDB
- IAM

## API Endpoints

| Method | Endpoint | Description |
|------|---------|------------|
| POST | /task | Create a new task |
| GET | /tasks | Fetch all tasks |
| GET | /task/{id} | Fetch task by ID |
| PUT | /task/{id} | Update task status |
| DELETE | /task/{id} | Delete task |

## Architecture
Client → API Gateway → AWS Lambda → DynamoDB

## Design Decisions
- Used UUID for unique task IDs
- DynamoDB chosen for serverless scalability
- FastAPI used for local simulation and API design clarity

## Security
- IAM roles with least privilege
- Input validation
- Proper HTTP status codes

## Scalability
- AWS Lambda auto scales with traffic
- DynamoDB supports high throughput
- Pay-per-use cost model

## Challenges & Learnings
- Designing REST APIs
- Understanding serverless architecture
- Handling edge cases and errors

## Deployment
- Local simulation using FastAPI
- Can be deployed to AWS Lambda using API Gateway

## Author
Pooja Chouhan
