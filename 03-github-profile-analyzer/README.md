# Day 3 - GitHub Profile Analyzer

An n8n workflow that retrieves public GitHub profile information using the **GitHub REST API** and analyzes the developer's profile by generating insights such as repository activity, community presence, and account age.

---

## Overview

This workflow demonstrates how to integrate with the GitHub API, process JSON responses, and use JavaScript to generate meaningful insights from a developer's public profile.

The workflow accepts a GitHub username, fetches profile details, classifies the developer based on repository count and followers, calculates account age, and returns a structured summary.

---

## Features

- Fetches public GitHub profile information
- Uses the GitHub REST API
- Calculates GitHub account age
- Categorizes developer activity based on public repositories
- Evaluates community presence using follower count
- Returns a clean, structured JSON response
- Demonstrates API integration and JavaScript data processing

---

## Workflow Architecture

```text
┌────────────────────┐
│ Manual Trigger     │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Edit Fields        │
│ (GitHub Username)  │
└─────────┬──────────┘
          │
          ▼
┌──────────────────────────┐
│ HTTP Request             │
│ GitHub Users API         │
└─────────┬────────────────┘
          │
          ▼
┌──────────────────────────┐
│ JavaScript Code          │
│--------------------------│
│ • Account Age            │
│ • Repo Classification    │
│ • Follower Classification│
│ • Output Formatting      │
└──────────────────────────┘
```

---

## Nodes Used

### 1. Manual Trigger

Starts the workflow manually by clicking **Execute Workflow**.

---

### 2. Edit Fields (Set Node)

Defines the GitHub username to analyze.

Example:

| Field | Value |
|-------|-------|
| username | SujiGayatri |

---

### 3. HTTP Request

Fetches public profile data from the GitHub Users API.

**Endpoint**

```text
https://api.github.com/users/{username}
```

Example:

```text
https://api.github.com/users/SujiGayatri
```

The API returns information such as:

- Name
- Username
- Public repositories
- Followers
- Following
- Profile URL
- Account creation date

---

### 4. Code (JavaScript)

Processes the API response and generates additional insights.

#### Repository Classification

| Public Repositories | Status |
|--------------------|----------------------|
| 50+ | Legendary Developer |
| 10–49 | Active Developer |
| Below 10 | Growing Developer |

---

#### Community Classification

| Followers | Classification |
|-----------|------------------------|
| 1000+ | Popular Developer |
| 100–999 | Active Community Member |
| Below 100 | Growing Community |

---

#### Additional Processing

The workflow also calculates:

- GitHub account age
- Developer status
- Community status
- Clean JSON output

---

## Sample Output

```json
{
  "developer": "Suji Gayatri",
  "username": "SujiGayatri",
  "profileUrl": "https://github.com/SujiGayatri",
  "publicRepositories": 18,
  "accountAge": 3,
  "followers": "Growing Community",
  "following": 20,
  "accountCreated": "2023-04-12T08:15:30Z",
  "status": "Active Developer"
}
```

---

## Concepts Learned

- Calling external REST APIs
- Dynamic URL generation
- Working with JSON responses
- JavaScript data transformation
- Conditional logic using JavaScript
- Date calculations
- Creating structured workflow outputs

---

## How to Use

1. Import the workflow into n8n.
2. Open the **Edit Fields** node.
3. Replace the username with any valid GitHub username.
4. Click **Execute Workflow**.
5. View the analyzed profile information in the **Code** node output.

---

## API Used

### GitHub Users API

Returns public information about any GitHub user.

Example endpoint:

```text
https://api.github.com/users/{username}
```

No authentication is required for basic usage, though authenticated requests allow higher rate limits.

---

## Workflow Purpose

This workflow is designed to practice:

- API integrations
- Dynamic HTTP requests
- JavaScript data processing
- Conditional logic
- JSON transformation
- Real-world automation scenarios

---

## Possible Enhancements

- Analyze repository languages
- Fetch pinned repositories
- Calculate total GitHub stars
- Display contribution statistics
- Analyze commit activity
- Generate a developer score
- Save results to Google Sheets
- Send GitHub profile summaries via email or Slack
- Compare multiple GitHub profiles

---

## License

This project is open source and available under the MIT License.

---

## Author

Built as part of an **n8n Learning Journey** to explore API integrations, JavaScript automation, and real-world data analysis using the GitHub REST API.