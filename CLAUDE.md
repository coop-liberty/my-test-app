# Project: my-test-app

## Overview
A Next.js full-stack application built with TypeScript and modern best practices.

## Tech Stack
- **Language**: TypeScript
- **Framework**: Next.js 14 (App Router)
- **Styling**: Tailwind CSS
- **Testing**: Jest + React Testing Library

## Project Structure
```
my-test-app/
├── src/
│   ├── app/           # Next.js App Router pages
│   ├── components/    # React components
│   ├── lib/           # Utility functions
│   └── styles/        # Global styles
├── public/            # Static assets
├── tests/             # Test files
└── package.json
```

## Development Standards

### Code Style
- Use strict TypeScript typing
- Prefer functional components with hooks
- Use named exports
- Follow conventional commits for git

### Git Workflow
- Use conventional commits (feat:, fix:, docs:, chore:, test:, refactor:)
- Create feature branches from main
- Squash merge PRs

### Testing
- Write tests for all business logic
- Aim for 80%+ coverage on critical paths
- Use React Testing Library for component tests

## Commands
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run test` - Run tests
- `npm run lint` - Run linter

## Recommended Agents
- @systems-architect - Architecture decisions
- @security-auditor - Security reviews
- @test-engineer - Test strategy
- @config-safety-reviewer - Configuration safety
