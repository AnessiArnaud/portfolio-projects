# My GitHub Portfolio

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fyour-username%2Fportfolio&env=GH_TOKEN,VC_TOKEN)

My personal portfolio website, built with [Next.js](https://nextjs.org/), [Tailwind CSS](https://tailwindcss.com/) and deployed to [Vercel](https://vercel.com/). Based on [chronark's site](https://chronark.com/). Some ideas borrowed from [leerob/leerob.io](https://github.com/leerob/leerob.io).

A Next.js portfolio website that automatically displays GitHub repository information. Data about user and projects are gathered via GitHub and Vercel API.

## Tech stack
- **Framework**: [Next.js](https://nextjs.org/) 16.2.10
- **Deployment**: [Vercel](https://vercel.com)
- **Styling**: [Tailwind CSS](https://tailwindcss.com) 4.3.1
- **UI**: [React](https://react.dev/) 19.2.6
- **Icons**: [React Icons](https://react-icons.github.io/react-icons/) 5.7.0
- **Node.js**: 24.x

## Project Information Features

The portfolio automatically displays comprehensive information for each repository in the `/projects` page. Here's what visitors can expect to see for each project:

### Repository Details
- **Project name** with gradient styling and clickable links
- **Description** from GitHub repository
- **Creation date** showing when the project was started
- **Star count** with compact number formatting
- **GitHub repository link** for easy access to source code

### Repository Analytics (for your own repositories)
- **Visitor statistics**: Unique repository visitors in the last 14 days and today
- **Security alerts**: Dependabot alerts categorized by severity (critical, high, medium, low)
- **AI agent contributions**: Counts of merged GitHub Copilot pull requests and Codex contributions, including labeled PRs and co-authored commits

### Deployment & Technology Detection
- **Vercel integration**: Shows deployment status, Node.js version, and framework info
- **Framework detection**: 
  - Next.js projects with Pages Router, App Router, or hybrid detection
  - Turbopack usage indicator
  - Next.js version upgrade recommendations
- **UI library detection**: Automatically identifies Tailwind CSS, React Bootstrap, Primer, and other libraries from package.json

### Data Sources
- **GitHub API**: Repository information, traffic data, security alerts, pull requests, and AI agent contribution signals
- **Vercel API**: Deployment information and project details
- **GraphQL queries**: Pinned repositories, organization data, Copilot-authored merged pull requests, Codex-labeled merged pull requests, and Codex co-authored commits

All data is cached and refreshed automatically to ensure good performance while providing up-to-date information.

## Running Locally

```sh
git clone https://github.com/your-username/portfolio.git
cd portfolio
```

### Environment variables
Create a `.env.local` file similar to [`.env.example`](https://github.com/your-username/portfolio/blob/main/.env.example).
```sh
cp .env.example .env.local
```
Add your tokens to the `.env.local` file:
```sh
# Required: GitHub Personal Access Token (needed for build-time API calls to fetch user data)
GH_TOKEN=YOUR_GH_TOKEN

# Optional: Vercel token to display deployment information
VC_TOKEN=YOUR_VERCEL_TOKEN
```

**Note:** `GH_TOKEN` is **required** for the application to build and run. The build process makes GitHub API calls to fetch your username and repository data. Without a valid token, the build will fail.

Then install dependencies and run the development server:
```sh
# Install dependencies.
npm install
# Start hacking.
npm run dev
```

Edit `data.json` to put your personal information there.

