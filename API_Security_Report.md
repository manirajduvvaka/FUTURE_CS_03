# API Security Risk Analysis Report

## Executive Summary

This report presents a security review of the JSONPlaceholder public REST API. The assessment focused on authentication, authorization, sensitive data exposure, HTTP methods, and rate-limiting observations. Testing was limited to normal API interactions and did not include exploitation attempts.

---

## Objectives

* Examine publicly accessible API endpoints.
* Review authentication and authorization.
* Identify potential security risks.
* Recommend security improvements.

---

## Tools Used

* Kali Linux
* Postman
* Firefox Browser

---

## API Tested

https://jsonplaceholder.typicode.com

---

## Endpoints Tested

| Method | Endpoint | Result  |
| ------ | -------- | ------- |
| GET    | /posts   | Success |
| GET    | /users   | Success |
| POST   | /posts   | Success |
| PUT    | /posts/1 | Success |
| DELETE | /posts/1 | Success |

---

## Findings

### Authentication

No authentication is required because this is a demonstration API.

**Risk:** Informational

---

### Authorization

The API is intentionally designed for testing and does not implement user authorization.

**Risk:** Informational

---

### Sensitive Data Exposure

The API returns sample names and email addresses only. No passwords, payment information, or confidential records were observed.

**Risk:** Low

---

### Rate Limiting

No obvious rate-limiting mechanism was observed during basic testing.

**Risk:** Low

---

## Risk Assessment

| Finding                         | Risk          |
| ------------------------------- | ------------- |
| Missing Authentication          | Informational |
| Missing Authorization           | Informational |
| Limited Sensitive Data Exposure | Low           |
| No Visible Rate Limiting        | Low           |

---

## Recommendations

* Implement authentication (OAuth 2.0 or JWT) for production APIs.
* Apply authorization checks based on user roles.
* Introduce API rate limiting to reduce abuse.
* Return only the minimum required data.
* Log and monitor API activity.

---

## Conclusion

The JSONPlaceholder API is intentionally designed as a public testing service. While it lacks authentication and authorization controls, these characteristics are expected for a demo environment. In a production API, stronger security controls would be necessary to protect sensitive data and prevent unauthorized access.

---

## Disclaimer

This assessment was performed against a public demonstration API intended for development and educational use. No unauthorized testing or exploitation was conducted.
