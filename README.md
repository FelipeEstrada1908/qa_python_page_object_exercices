# QA Python: Page Object Model (POM) Exercises

This repository contains practical exercises for web test automation using **Python**, **Selenium WebDriver**, and **Pytest**, fully implementing the **Page Object Model (POM)** design pattern.

## Project Structure

The project follows the POM architecture to decouple page element locators and interactions from the actual test logic:

* **`page_object_practice_task1.py`**: Automated test to validate the "Occupation" field within the user profile. It implements explicit waits (`WebDriverWait`) to handle dynamic element rendering safely.
* **`page_object_practice_task2.py`**: Automated test to verify that the logged-in user's email address correctly displays in the header component of the main page after a successful login.

## Tech Stack & Tools
* **Python 3.x**
* **Selenium WebDriver**
* **Pytest** (Testing Framework)
* **PyCharm** (IDE)

## Local Setup & Execution

1. Clone this repository.
2. Ensure your virtual environment (`.venv`) is active.
3. Install the required dependencies:
    ```bash
    pip install selenium pytest
    ```
4. Run the tests using Pytest via terminal:
    ```bash
    pytest page_object_practice_task1.py
    pytest page_object_practice_task2.py
    ```