# Web Calculator (Spring Boot + JavaScript)

## Overview
This project is a web-based calculator built with Spring Boot (Java) on the backend and HTML/CSS/JavaScript on the frontend. It supports basic arithmetic operations as well as full mathematical expression evaluation. The frontend provides a simple dashboard that displays results and a calculation history. Large numbers are formatted correctly without scientific notation.

## Features
- Basic arithmetic operations (+, -, *, /)
- Full expression evaluation with operator precedence
- Support for parentheses
- Custom mathematical expression parser written in Java
- Web dashboard with input field, result display, and history
- Number formatting for large values

## Technologies Used
- Java 17+
- Spring Boot
- Maven
- HTML, CSS, JavaScript
- Fetch API

## Project Structure
src/
└── main/
├── java/com/example/calculator/controller/
│       └── CalculatorController.java
└── resources/static/
└── index.html

Kod

## Installation
1. Clone the repository:
git clone <repository-url>

Kod

2. Open the project in IntelliJ IDEA or another Java IDE.

3. Run the application:
mvn spring-boot:run

Kod

The server will start at:
http://localhost:8080

Kod

## API Documentation

### Basic Calculation
Endpoint:
GET /api/calculate?a=5&b=3&op=*

Kod

Response:
15

Kod

Parameters:
- a: first number
- b: second number
- op: operator (+, -, *, /)

### Expression Evaluation
Endpoint:
GET /api/evaluate?expression=2+3*5-4/2

Kod

Response:
13

Kod

Supports parentheses:
(2+3)*4 -> 20

Kod

## Dashboard
Open the following URL in a browser:
http://localhost:8080/

Kod

The dashboard allows you to enter expressions, calculate results, and view a history of previous calculations. Large numbers are formatted using Swedish locale formatting.

## Examples
- 3*4 -> 12
- 7890*4876 -> 38 471 640
- 68945*42987 -> 2 963 738 715
- (2+3)*4 -> 20

## License
This project is free to use for learning, development, and demonstration purposes.

## Author
Erika Rakoviczki
Stockholm, Sweden