# Submission Form Backend

A backend web application and API built as part of the **freeCodeCamp Back End Development and APIs** curriculum, handling HTML form submissions, request body parsing, input validation, and structured server responses.

## Overview

This project focuses on processing client-submitted data on the server side. It demonstrates how Express parses incoming form payloads (`application/x-www-form-urlencoded` and `application/json`), validates required fields, handles invalid inputs gracefully, and returns clear confirmation or error responses.

## Key Features

* **Form Data Parsing:** Processes URL-encoded form submissions and JSON request bodies via Express middleware.
* **Server-Side Validation:** Checks for required fields, valid data formats, and missing inputs before processing.
* **Structured Responses:** Returns clear JSON payloads or confirmation feedback upon successful submission.
* **Error Handling:** Handles malformed requests or validation failures with appropriate HTTP status codes (`400 Bad Request`).

## Tech Stack

* **Node.js** & **Express** — Server runtime, routing, and body-parsing middleware.
* **HTML / CSS** *(if serving a frontend form)* — Client submission interface.
* **REST API / JSON** — Data exchange format.
* **Git & GitHub** — Version control and repository hosting.

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/has-dev11/fCC-Backend-Submission-Form.git](https://github.com/has-dev11/fCC-Backend-Submission-Form.git)
   cd fCC-Backend-Submission-Form
   
