# CLAUDE.md - AI Assistant Guide for hello-world-api

## Project Overview

**hello-world-api** is a simple REST API built with Express.js that provides Hello World endpoints and health monitoring. This is a Node.js CommonJS project designed as a lightweight demonstration API.

**Tech Stack:**
- **Runtime:** Node.js
- **Framework:** Express 5.2.1
- **Module System:** CommonJS
- **Package Manager:** npm

## Codebase Structure

```
hello-world-api/
├── index.js              # Main application file (Express server + routes)
├── package.json          # Project dependencies and scripts
├── package-lock.json     # Locked dependency versions
├── .gitignore           # Git ignore rules (node_modules)
└── node_modules/        # Dependencies (gitignored)
```

### Key Files

**index.js** (`/home/user/hello-world-api/index.js`)
- Single-file application containing all server logic
- Exports the Express app for potential testing
- Defines all API routes
- Configures server on PORT 3000 (or environment variable)

**package.json** (`/home/user/hello-world-api/package.json`)
- Defines project metadata and dependencies
- Scripts: `start` (runs server), `test` (placeholder)
- Single production dependency: express ^5.2.1

## API Endpoints

All endpoints return JSON responses.

| Method | Path | Description | Response |
|--------|------|-------------|----------|
| GET | `/` | Root endpoint | `{ message: 'Hello World!' }` |
| GET | `/hello` | Hello endpoint | `{ message: 'Hello World!' }` |
| GET | `/hello/:name` | Personalized greeting | `{ message: 'Hello {name}!' }` |
| GET | `/health` | Health check | `{ status: 'ok', uptime: <seconds> }` |

### Testing Endpoints Locally

```bash
# Start the server
npm start

# In another terminal:
curl http://localhost:3000/
curl http://localhost:3000/hello
curl http://localhost:3000/hello/Claude
curl http://localhost:3000/health
```

## Development Workflows

### Setup

```bash
# Install dependencies
npm install

# Start the server
npm start
```

### Making Changes

1. **Read before modifying:** Always read `index.js` before suggesting changes
2. **Test locally:** Start the server and test endpoints after changes
3. **Follow existing patterns:** Match the current code style and structure
4. **Keep it simple:** This is a minimal API; avoid over-engineering

### Git Workflow

**Current Branch:** `claude/claude-md-mkq0hbl1bh5g375s-av1xz`

**Commit Message Style** (based on git history):
- Use imperative mood: "Add feature" not "Added feature"
- Be descriptive but concise
- Examples from history:
  - "Add health check endpoint"
  - "Add Hello World API with Express"

**Standard Git Operations:**
```bash
# Check status
git status

# Stage changes
git add <files>

# Commit
git commit -m "Descriptive message"

# Push to current branch
git push -u origin claude/claude-md-mkq0hbl1bh5g375s-av1xz
```

## Code Conventions

### Style Guidelines

1. **CommonJS Modules:** Use `require()` and `module.exports`
2. **Route Handlers:** Arrow functions with `(req, res)` parameters
3. **JSON Responses:** Always use `res.json()` for API responses
4. **Error Handling:** Currently minimal; add as needed for production
5. **Port Configuration:** Use `process.env.PORT` with fallback to 3000
6. **Indentation:** 2 spaces (based on existing code)
7. **Semicolons:** Used consistently throughout

### Patterns to Follow

**Adding New Routes:**
```javascript
app.get('/new-endpoint', (req, res) => {
  res.json({ message: 'Response data' });
});
```

**Using Route Parameters:**
```javascript
app.get('/endpoint/:param', (req, res) => {
  const value = req.params.param;
  res.json({ message: `Value: ${value}` });
});
```

## Testing Strategy

**Current State:** No test framework configured yet.

**Recommended Approach for AI Assistants:**
- Manual testing via `curl` or HTTP client
- Suggest adding Jest or Mocha if test coverage is requested
- Test server starts without errors
- Verify all endpoints return expected JSON structure
- Check health endpoint returns valid uptime

**If Adding Tests:**
1. Install test framework: `npm install --save-dev jest` or `mocha`
2. Create `test/` directory
3. Update package.json test script
4. Follow AAA pattern: Arrange, Act, Assert

## AI Assistant Guidelines

### Before Making Changes

✅ **DO:**
- Read `index.js` before suggesting modifications
- Check `package.json` for current dependencies
- Understand the existing route structure
- Test endpoints after changes
- Keep the codebase simple and focused
- Match existing code style (CommonJS, arrow functions, 2-space indent)

❌ **DON'T:**
- Add unnecessary dependencies
- Over-engineer solutions
- Create multiple files unless requested
- Add TypeScript without explicit request
- Change module system (keep CommonJS)
- Add complex error handling unless needed

### Common Tasks

**Adding a New Endpoint:**
1. Read `index.js` to understand current routes
2. Add new route following existing patterns
3. Place before `app.listen()` call
4. Test with curl or similar tool
5. Commit with clear message

**Modifying Existing Endpoint:**
1. Read the current implementation
2. Make minimal changes to achieve goal
3. Preserve response structure unless changing is the goal
4. Test functionality
5. Commit changes

**Adding Dependencies:**
1. Check if truly necessary
2. Install with `npm install <package>`
3. Update code to use new dependency
4. Test that server still starts correctly
5. Commit both package.json and package-lock.json changes

**Debugging:**
1. Check server starts: `npm start`
2. Verify no syntax errors in console
3. Test endpoints individually
4. Check for typos in route paths
5. Verify JSON response structure

### Security Considerations

⚠️ **Current Vulnerabilities:**
- No input validation on route parameters
- No rate limiting
- No authentication/authorization
- No CORS configuration
- No helmet or security headers

**When Adding Features:**
- Validate user input if accepting query params or body data
- Sanitize dynamic content in responses (avoid XSS)
- Don't expose sensitive information in error messages
- Consider adding helmet.js for production use
- Add CORS if needed for frontend integration

### Performance Notes

- Current setup is synchronous; suitable for simple API
- No database or external services (fully in-memory)
- Server restart clears uptime counter
- Single-threaded; no clustering configured

## Deployment Considerations

**Environment Variables:**
- `PORT`: Server port (default: 3000)

**Production Checklist (if deploying):**
- [ ] Add error handling middleware
- [ ] Configure CORS appropriately
- [ ] Add request logging (morgan)
- [ ] Add security headers (helmet)
- [ ] Set up process manager (PM2)
- [ ] Configure environment variables
- [ ] Add proper logging solution
- [ ] Implement graceful shutdown
- [ ] Add API documentation (Swagger/OpenAPI)

## Quick Reference

**Start Server:**
```bash
npm start
```

**Test All Endpoints:**
```bash
curl http://localhost:3000/
curl http://localhost:3000/hello
curl http://localhost:3000/hello/World
curl http://localhost:3000/health
```

**File to Edit for Routes:**
- `index.js` (lines 5-19 contain all routes)

**Main Entry Point:**
- `index.js` (exported app on line 25, server start on line 21)

## Recent Changes

- **ddfe4c0:** Add health check endpoint
- **5229923:** Add Hello World API with Express

---

**Last Updated:** 2026-01-22
**For AI Assistants:** This guide helps you understand and modify this codebase effectively. Always read code before changing it, keep solutions simple, and test your changes.
