# Interviewbuddy

Interviewbuddy is an AI-powered interview practice backend built with Spring Boot. It uses Google Gemini to generate interview questions, validate answers, and produce topic-wise feedback, while MySQL stores users and generated questions.

## Features

- User signup and login endpoints
- AI-generated interview questions using Gemini 2.5 Flash
- Answer validation with a True/False result and explanation
- Topic-wise feedback based on stored question outcomes
- MySQL persistence through Spring Data JPA

## Tech Stack

- Java 21
- Spring Boot 3.5.7
- Spring Web
- Spring Data JPA
- MySQL
- Google GenAI SDK for Java
- Maven

## Project Structure

```text
src/main/java/com/interviewbuddy/interviewbuddy/
├── InterviewbuddyApplication.java
├── Questions/
│   ├── QuestionRepository.java
│   └── Questions.java
└── Users/
    ├── Response.java
    ├── User.java
    ├── UserController.java
    ├── UserRepository.java
    └── Validation.java
```

## Prerequisites

- JDK 21
- MySQL running locally
- A Gemini API key

## Setup

1. Create a MySQL database named `interviewbuddy`.

2. Review `src/main/resources/application.properties` and update the datasource settings for your local MySQL setup if needed.

3. Set your Gemini API key as an environment variable:

```bash
export GEMINI_API_KEY="your-api-key"
```

4. Run the application:

```bash
./mvnw spring-boot:run
```

5. Run tests:

```bash
./mvnw test
```

## API Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/helloworld` | Health-check style sample endpoint |
| POST | `/Signup` | Create a user |
| POST | `/Login` | Check user credentials |
| POST | `/GenerateQuestion` | Generate and store an interview question |
| POST | `/ValidateAnswer` | Validate an answer and store correctness |
| POST | `/Feedback?type=<topic>` | Generate feedback for a topic |

### Example Requests

Signup:

```json
{
  "id": 1,
  "username": "kavya",
  "password": "example-password"
}
```

Generate a question:

```json
{
  "question": "Java",
  "userid": 1
}
```

Validate an answer:

```json
{
  "question": "What is encapsulation in Java?",
  "answer": "Encapsulation binds data and methods together and restricts direct access to internal state.",
  "userid": 1
}
```

## Notes

- This repository contains the backend service only.
- Keep API keys and database credentials out of source control.
- The current authentication flow is a simple prototype and should be hardened before production use.
