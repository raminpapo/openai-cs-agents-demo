# Root Directory Documentation

## Purpose

The root directory contains the fundamental configuration and documentation files that define the project's structure, legal terms, and setup instructions.

## Key Concepts

### Repository Structure
This is a monorepo containing:
1. **Frontend** (`ui/`): Next.js React application
2. **Backend** (`python-backend/`): FastAPI application with OpenAI Agents SDK
3. **Configuration**: Root-level setup files

### Project Identity
- **Name**: Customer Service Agents Demo
- **Owner**: OpenAI
- **License**: MIT
- **Year**: 2025
- **Purpose**: Demonstration of AI agent orchestration for customer service

## Architecture Overview

```
openai-cs-agents-demo/
├── .gitignore          # Version control exclusions
├── LICENSE             # Legal terms (MIT)
├── README.md           # Project documentation
├── screenshot.jpg      # Visual documentation
├── python-backend/     # Backend application
└── ui/                 # Frontend application
```

## Development Workflow

### Initial Setup
1. Clone repository
2. Read LICENSE for legal terms
3. Follow README.md for environment setup
4. Configure API keys (see .gitignore for excluded .env)

### Development
- .gitignore ensures clean commits
- Both backend and frontend can run independently
- README provides running instructions

## Dependencies

### Backend (Python)
- Managed in `python-backend/requirements.txt`
- Virtual environment excluded by .gitignore

### Frontend (Node.js)
- Managed in `ui/package.json`
- node_modules excluded by .gitignore

## Documentation Flow

1. **README.md**: Entry point for developers
2. **LICENSE**: Legal framework
3. **.gitignore**: Development environment setup
4. **screenshot.jpg**: Visual reference

## Security Considerations

- `.env` files are gitignored (API keys, secrets)
- No credentials committed to repository
- Virtual environments excluded
- Build artifacts excluded

## Maintenance

### When to Update
- **LICENSE**: Typically stable (MIT)
- **README.md**: Update for new features, setup changes
- **.gitignore**: Add new exclusions as project evolves
- **screenshot.jpg**: Update when UI changes significantly

## Integration Points

- **CI/CD**: Reads .gitignore for clean builds
- **Documentation**: README referenced by developers
- **Legal**: LICENSE governs all usage
- **Development**: .gitignore shapes local environment

---

**Last Updated**: 2025-11-18
**Directory**: Root (`/`)
