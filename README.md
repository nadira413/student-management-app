# Student Management System ☁️

A cloud-based Student Management System built using **AWS services**. This project allows users to add student records through a web interface and store them in Amazon DynamoDB.

## 🚀 Live Demo

[Open Student Management System](https://student-management-app.amplify.app/)

## 🛠️ Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Hosting:** AWS Amplify
- **Backend:** AWS Lambda (Python)
- **API:** Amazon API Gateway
- **Database:** Amazon DynamoDB
- **Version Control:** Git & GitHub

## ✨ Features

- Add new student records.
- Enter student ID, name, department and year.
- Store student information in DynamoDB.
- Connect the frontend to the backend through API Gateway.
- Display success or error messages.
- Host the application using AWS Amplify.

## 🏗️ Architecture

The application follows a serverless architecture.

```text
User
  |
  v
AWS Amplify (Frontend)
  |
  v
Amazon API Gateway
  |
  v
AWS Lambda (Python)
  |
  v
Amazon DynamoDB
```

## ⚙️ AWS Services

| Service     | Purpose                        |
| ----------- | ------------------------------ |
| AWS Amplify | Hosts the frontend             |
| API Gateway | Provides the REST API endpoint |
| AWS Lambda  | Processes student data         |
| DynamoDB    | Stores student records         |

## 📂 Project Structure

```text
student-management-app/
│
├── index.html
├── package.json
└── README.md
```

## 🧪 How It Works

1. Open the deployed web application.
2. Enter the student's details.
3. Click **Add Student**.
4. The frontend sends a POST request to API Gateway.
5. API Gateway invokes the Lambda function.
6. Lambda stores the student record in DynamoDB.
7. The application displays a confirmation message.

## 🎯 Learning Outcomes

Through this project, I gained practical experience with:

- Building serverless applications on AWS.
- Creating and configuring Lambda functions.
- Working with DynamoDB.
- Integrating API Gateway with Lambda.
- Deploying a web application using AWS Amplify.
- Connecting GitHub with AWS Amplify.
- Configuring Cross-Origin Resource Sharing (CORS).

## 👩‍💻 Author

**Nadira Noorul Nazer**

Computer Science and Engineering Student

