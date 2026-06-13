# GitHub API

## Overview
GitHub API allows developers to manage repositories 
programmatically. You can create, retrieve, update, 
and delete repositories.

## Base URL
https://api.github.com

## Authentication
GitHub API uses Bearer token authentication. 
Include your token in every request header:

Authorization: Bearer YOUR_TOKEN

## Available Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /repos/{owner}/{repo} | Retrieve a specific repository |
| POST | /user/repos | Create a new repository |
| PATCH | /repos/{owner}/{repo} | Partially update a repository |
| DELETE | /repos/{owner}/{repo} | Delete a repository |
| GET | /repos/{owner}/{repo}/contributors | List repository contributors |

## Error Codes

| Code | Description |
|---|---|
| 200 | Request successful |
| 201 | Repository created successfully |
| 204 | No content — deletion successful |
| 400 | Bad request — missing or invalid fields |
| 401 | Unauthorized — missing or invalid token |
| 403 | Forbidden — insufficient permissions |
| 404 | Repository does not exist |