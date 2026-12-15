# QA Engineering Portfolio

**DeMarko Clay Moore** · [@demrkmoore-cell](https://github.com/demrkmoore-cell)

This repository is the central showcase for my seven QA engineering projects. The projects demonstrate hands-on work in manual and functional testing, REST API testing, backend validation, database testing, UI automation, and CI/CD.

## Portfolio Overview

For a concise recruiter-friendly introduction to my QA focus, technical capabilities, and portfolio audit snapshot, start here:

[**Read the QA Portfolio Overview →**](PORTFOLIO-OVERVIEW.md)

The overview is intentionally separate from the project list below, so visitors can get the big picture first and explore individual repositories afterward.

## Project Portfolio

### 1. [Spring Boot API Testing](https://github.com/demrkmoore-cell/Spring-Boot-API-Testing)
**Java 17 · Spring Boot 4 · Spring MVC · Maven · JUnit 5 · MockMvc**

A task-management REST API with create, retrieve, update, and delete endpoints, HTTP status-code handling, and request validation. Automated coverage verifies successful operations, missing-resource responses, invalid input, and application startup.

- **6 controller tests** validate controller behavior, including successful requests, missing task IDs, blank titles, and title/description length limits.
- **10 HTTP integration tests** exercise the API against a running Spring Boot application with embedded Tomcat, covering CRUD workflows, 404 responses, and validation failures.
- **1 application-context test** verifies that the Spring application context loads successfully.
- **Latest verified test result: 17 tests passed, 0 failures, 0 errors, 0 skipped.**
- Uses in-memory task storage; no external database is required.

### 2. [TypeScript Playwright Learning](https://github.com/demrkmoore-cell/TypeScript-Playwright-Learning)
**TypeScript · Playwright · API Testing · UI Automation**

A hands-on Playwright project covering browser automation, API testing, JSONPlaceholder CRUD workflows, request mocking, and automated checks.

### 3. [QA Automation Framework](https://github.com/demrkmoore-cell/QA-Automation-Framework)
**Python · Pytest · Playwright · FastAPI · GitHub Actions**

A test automation framework demonstrating API and browser-based testing, with automated CI workflows configured for multiple operating systems.

### 4. [QA API Test Platform](https://github.com/demrkmoore-cell/QA-API-Test-Platform)
**Python · FastAPI · PostgreSQL · Playwright · Pytest**

An API-focused testing platform covering backend behavior, database-backed test scenarios, and UI checks, with automated workflow execution.

### 5. [Advanced SQL Testing](https://github.com/demrkmoore-cell/Advanced-SQL-Testing)
**SQL · PostgreSQL · Python · Pytest**

A database testing project focused on SQL queries, data validation, and repeatable automated database checks.

### 6. [E-Commerce QA](https://github.com/demrkmoore-cell/E-Commerce-QA)
**Functional Testing · Regression Testing · API Testing · UI Automation**

An e-commerce testing project combining documented test coverage with API and browser-based automated checks.

### 7. [Java Selenium Automation](https://github.com/demrkmoore-cell/Java-Selenium-Automation)
**Java 17 · Selenium · JUnit 5 · Maven · GitHub Actions**

A browser automation project using Selenium and JUnit to exercise e-commerce user workflows, with tests executed through Maven and GitHub Actions.

## Technical Skills Demonstrated

- **Testing:** Manual testing, functional testing, regression testing, API testing, integration testing, UI testing, data validation
- **Automation:** Playwright, Selenium, Pytest, JUnit 5
- **Languages:** Python, Java, TypeScript, SQL
- **API and backend:** REST APIs, FastAPI, Spring Boot, Spring MVC, MockMvc
- **Data:** PostgreSQL, SQL queries, database validation
- **Tools and CI/CD:** Git, GitHub, GitHub Actions, Maven, Postman

## About the Author

I am DeMarko Clay Moore, a QA engineering practitioner building practical projects in software testing and test automation. I independently develop and maintain the projects linked in this portfolio.

- **GitHub:** [@demrkmoore-cell](https://github.com/demrkmoore-cell)
