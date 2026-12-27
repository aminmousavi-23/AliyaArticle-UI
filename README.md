<div align="center">

# AliyaArticle UI

**A clean, RTL-first Persian interface for reading and writing articles.**

![React](https://img.shields.io/badge/React-19-0891B2?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strongly_typed-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-build-7c3aed?logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-routing-CA4245?logo=reactrouter&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-HTTP-D97706?logo=axios&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20.19%2B_%7C_22.12%2B-3F8F3F?logo=nodedotjs&logoColor=white)

</div>
A frontend for the AliyaArticle platform, built with **React**, **TypeScript** and **Vite**.

# AliyaArticle UI

A clean, RTL-first (Persian) frontend for the AliyaArticle platform, built with **React**, **TypeScript** and **Vite**.

## Features

- Browse published articles with category filtering, search and pagination
- Article reader with tags, estimated read time and comments
- Block-based article editor (text and image blocks) with draft and publish actions
- Category and tag management
- "My articles" page for managing your own drafts and published posts
- JWT authentication with automatic token refresh
- Toast notifications and confirmation dialogs
- Fully RTL layout with a custom design system (no CSS framework)

## Tech Stack

| Area          | Technology                          |
|---------------|-------------------------------------|
| Framework     | React 19, TypeScript                |
| Build Tool    | Vite                                |
| Routing       | React Router                        |
| HTTP Client   | Axios                               |
| Styling       | Plain CSS with design tokens        |
| Linting       | ESLint, typescript-eslint           |

## Project Structure

```
src/
├── api/          # Thin API wrappers, one file per resource
├── components/   # Reusable UI components (cards, editor, dialogs, navbar)
├── context/      # Auth and toast providers
├── enums/        # Shared enums matching the backend
├── lib/          # API client, auth storage, JWT, filters, formatting
├── pages/        # One component per route
├── styles/       # CSS split by concern (tokens, base, layout, components)
└── types/        # API request and response types
```

## Getting Started

### Prerequisites

- Node.js 20.19+ or 22.12+
- The [AliyaArticle API](../README.md) running on `http://localhost:5000`

### Run

```bash
git clone <repository-url>
cd AliyaArticle-UI
npm install
npm run dev
```

The app runs at `http://localhost:5173`. In development, Vite proxies all `/api` requests to the backend, so no CORS setup is needed.

### Configuration

To use a different backend URL, copy `.env.example` to `.env`:

```env
VITE_API_BASE_URL=http://localhost:5000
```

> When using `VITE_API_BASE_URL`, add your UI origin to `UIDomains` in the API's `appsettings` file so CORS allows it.

## Scripts

| Command           | Description                       |
|-------------------|-----------------------------------|
| `npm run dev`     | Start the development server      |
| `npm run build`   | Type-check and build for production |
| `npm run preview` | Preview the production build      |
| `npm run lint`    | Run ESLint                        |

## Routes

| Path            | Description                          | Access        |
|-----------------|--------------------------------------|---------------|
| `/`             | Article list with search and filters | Public        |
| `/article/:id`  | Article reader and comments          | Public        |
| `/categories`   | Categories list                      | Public        |
| `/tags`         | Tags list                            | Public        |
| `/login`        | Sign in                              | Public        |
| `/register`     | Create an account                    | Public        |
| `/write`        | Article editor                       | Authenticated |
| `/my-articles`  | Manage your articles                 | Authenticated |

> Creating articles, categories and tags requires an Admin account on the API.

## Authentication

Access and refresh tokens are stored in `localStorage`. The Axios client attaches the access token to every request and, on a `401` response, refreshes the token once and retries. Concurrent requests wait for a single refresh. If the refresh fails, the user is logged out automatically.
