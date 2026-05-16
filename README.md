# Selenium WebDriver Course — Section 14 Starter

Starter repository for **Section 14: AI-Powered Test Automation** of the Selenium WebDriver course.

If you are joining at Section 14, or returning after a break without your local project, clone this and open it in [Cursor](https://cursor.com). You'll be at the same starting point as everyone else.

## What's inside

A Selenium WebDriver project built across the earlier sections of the course, covering two practice pages on [practicetestautomation.com](https://practicetestautomation.com):

| Layer | Contents |
|---|---|
| Page objects | `LoginPage`, `SuccessfulLoginPage`, `ExceptionsPage`, `BasePage` |
| Test classes | `LoginTests`, `ExceptionsTests`, `BaseTest` |
| Test suites | `FullRegressionSuite.xml`, `SmokeTestSuite.xml`, `DebugSuite.xml` |

## Tech stack

| Tool | Version |
|---|---|
| Java | 21 |
| Selenium WebDriver | 4.23.0 |
| TestNG | 7.10.2 |
| Maven | 3.x |

## Getting started

**Clone the repo**
```bash
git clone https://github.com/dimashyshkin/ai-powered-selenium-starter.git
cd ai-powered-selenium-starter
```

**Open in Cursor**

Open the project folder in [Cursor](https://cursor.com) and follow along from Lecture 124.

**Run the tests**
```bash
# Run full regression suite
mvn test

# Run smoke suite only
mvn test -DsuiteXmlFile=SmokeTestSuite.xml

# Run debug suite
mvn test -DsuiteXmlFile=DebugSuite.xml
```

## Course context

This repo is used starting at **Lecture 124 — Setting Up Cursor for AI-Assisted Testing**.

Section 14 covers:
- AI tools and workflows for test automation
- Setting up Cursor as an AI-assisted IDE
- Teaching AI about your project with context files
- Connecting AI to a live browser with MCP
- Generating page objects and test suites with AI
- Reviewing and improving AI output

## Questions

Post in the course Q&A section.
