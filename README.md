# GitHub Profile Explorer

A lightweight, responsive web application that allows users to search
for GitHub profiles and explore their public repositories using the
GitHub REST API.

The project is built using HTML, CSS, and Vanilla JavaScript, focusing
on API integration, asynchronous JavaScript, DOM manipulation, and
responsive web development.

## Overview

GitHub Profile Explorer provides a simple interface for discovering
GitHub users and viewing their publicly available profile information
and repositories without having to navigate directly to GitHub.

Users can search by username and retrieve profile details, repository
information, programming languages, and repository statistics.

## Features

-   **GitHub User Search:** Search for GitHub users using their
    username.
-   **Profile Information:** Display profile picture, username, name,
    bio, and follower count.
-   **Public Repositories:** Fetch and display the user's public
    repositories.
-   **Repository Statistics:** Display repository stars and primary
    programming language.
-   **Repository Links:** Visit individual repositories directly on
    GitHub.
-   **Loading State:** Display a loading indicator while API requests
    are processing.
-   **Error Handling:** Handle invalid usernames and failed API
    requests.
-   **Empty State:** Display appropriate messages when no search has
    been performed or no repositories are available.
-   **Responsive Design:** Adapt the interface to desktop, tablet, and
    mobile screens.

## Tech Stack

  Technology                Purpose
  ------------------------- ----------------------------------------
  HTML5                     Application structure
  CSS3                      Styling and responsive layouts
  JavaScript (Vanilla JS)   Application logic and DOM manipulation
  GitHub REST API           Fetching public GitHub information
  Fetch API                 Making HTTP requests
  Git & GitHub              Version control and project hosting

## API Integration

This project uses the GitHub REST API to retrieve publicly available
user and repository information.

### 1. User Profile Endpoint

``` http
GET https://api.github.com/users/{username}
```

Retrieves: - Username - Profile picture - Name - Bio - Followers -
Following - Public repository count

### 2. User Repositories Endpoint

``` http
GET https://api.github.com/users/{username}/repos
```

Retrieves: - Repository name - Repository description - Star count -
Primary programming language - Repository URL

**Authentication:** No authentication is required for the public
information used in this project.

**Note:** Unauthenticated GitHub REST API requests are subject to rate
limits.

## Project Structure

``` text
github-profile-explorer/
│
├── index.html
│
├── css/
│   ├── style.css
│   └── responsive.css
│
├── js/
│   ├── api.js
│   ├── script.js
│   ├── ui.js
│   └── utils.js
│
├── assets/
│   └── images/
│
└── README.md
```

### File Responsibilities

  File               Responsibility
  ------------------ -------------------------------------------
  `index.html`       Main application structure
  `style.css`        General application styling
  `responsive.css`   Responsive layouts
  `api.js`           GitHub API requests and response handling
  `script.js`        Application logic and event handling
  `ui.js`            Dynamic UI rendering and state management
  `utils.js`         Reusable helper functions
  `assets/`          Images and other static assets

## Application Workflow

1.  The user enters a GitHub username in the search field.
2.  JavaScript captures and validates the input.
3.  The application sends a request to the GitHub REST API.
4.  GitHub returns the requested information in JSON format.
5.  JavaScript processes the API response.
6.  The profile and repository information are dynamically rendered on
    the page.
7.  Appropriate loading, error, or empty states are displayed when
    necessary.

## Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the repository

``` bash
git clone https://github.com/yourusername/github-profile-explorer.git
```

### 2. Navigate to the project directory

``` bash
cd github-profile-explorer
```

### 3. Open the project

Open the project folder in Visual Studio Code.

### 4. Run the application

Use the VS Code Live Server extension or another local development
server to launch `index.html`.

### 5. Start exploring

Enter any valid public GitHub username and explore the profile
information and repositories.

## Usage

1.  Launch the application.
2.  Enter a GitHub username.
3.  Click the Search button.
4.  View the user's public profile information.
5.  Browse their public repositories.
6.  Check repository stars and programming languages.
7.  Click a repository link to open it on GitHub.

## Architecture

The application follows a modular frontend architecture based on
separation of concerns.

-   **Presentation Layer:** HTML and CSS handle the visual structure and
    layout.
-   **Application Logic Layer:** JavaScript manages user interactions,
    application flow, and UI states.
-   **Data Access Layer:** `api.js` handles communication with the
    GitHub REST API.

This modular approach keeps the application organised, maintainable, and
easier to extend.

## Learning Objectives

Through this project, the following concepts are explored:

-   Working with third-party REST APIs.
-   Understanding HTTP requests and responses.
-   Using the JavaScript Fetch API.
-   Handling asynchronous operations with Promises and Async/Await.
-   Working with JSON data.
-   Performing dynamic DOM manipulation.
-   Implementing loading, error, and empty states.
-   Organising JavaScript using modular architecture.
-   Building responsive web interfaces.
-   Understanding API rate limits and basic API security.

## Future Improvements

Potential enhancements for future versions:

-   Repository sorting by stars and update date.
-   Repository filtering by programming language.
-   Pagination for repository listings.
-   Dark and light theme support.
-   Improved search suggestions.
-   More detailed repository information.
-   Enhanced accessibility.

## License

This project is developed for educational and learning purposes. A
license can be added once the project licensing terms have been decided.

------------------------------------------------------------------------

**Built as a hands-on frontend development project to strengthen
JavaScript, API integration, and practical software development
skills.**
