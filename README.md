# # Day 5 Assignment: Technical Writing
## Name: Zamzam Mohamud Aden

## A) User Manual Procedure: Setting Up a GitHub Repository

### Prerequisites
- A computer with internet access
- A web browser
- A GitHub account

### Steps
1. Open your web browser.
   Expected result: The browser window opens.
2. Go to github.com and sign in.
   Expected result: Your GitHub dashboard appears.
3. Click the + icon at the top right.
   Expected result: A dropdown menu appears.
4. Click New repository.
   Expected result: The Create a new repository page opens.
5. Type a repository name, for example aheen_day_five.
   Expected result: A green message says the name is available.
6. Select Public.
   Expected result: The Public option is selected.
7. Turn on Add README.
   Expected result: The switch changes from Off to On.
8. Click Create repository.
   Expected result: Your new repository page opens with a README.md file.

[Screenshot: The new repository page showing the repository name, Public label, and README.md file.]

### Troubleshooting
- Problem: The repository name is already taken.
  Solution: Choose a different name or add a number to it.
- Problem: You cannot sign in.
  Solution: Check your email and password, or click Forgot password.
- Problem: The Create repository button does not work.
  Solution: Make sure the repository name is filled in and available.

## B) API Reference Entry: Create a Task

### Endpoint
POST /api/tasks

### Description
Creates a new task for the signed-in user.

### Authentication
Send this header with every request:
Authorization: Bearer YOUR_TOKEN

### Request Body
| Field | Type | Required | Description |
| --- | --- | --- | --- |
| title | string | Yes | The name of the task |
| description | string | No | More details about the task |
| due_date | string | No | The due date, for example 2026-12-30 |

### Example Request
POST /api/tasks
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json

{
  "title": "Finish Day 5 assignment",
  "description": "Write the user manual and API reference",
  "due_date": "2026-12-30"
}

### Example Response: 201 Created
{
  "id": 1,
  "title": "Finish Day 5 assignment",
  "description": "Write the user manual and API reference",
  "due_date": "2026-12-30",
  "status": "pending"
}

### Error Codes
- 400 Bad Request: The title is missing or the data is invalid.
- 401 Unauthorized: The token is missing or incorrect.
