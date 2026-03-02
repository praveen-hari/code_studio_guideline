# Lesson 3 — Custom Instructions: Teaching AI Your Standards

<div class="lesson-hero">
  <h1>🎓 Custom Instructions: Making Your Coding Standards Permanent</h1>
  <p>Learn how to encode your team's coding practices, architecture patterns, and security rules into Custom Instructions so every agent follows them automatically.</p>
</div>

<div class="lesson-meta">
  <span>⏱ Reading time: ~30 minutes</span>
  <span>🎯 Pillar: Repo Readiness</span>
  <span>🔧 Code Studio Features: Custom Instructions, Path-Specific Instructions, Handoffs</span>
  <span>📦 Prerequisites: Lesson 0, Lesson 1, Lesson 2</span>
</div>

---

## What You Will Learn

By the end of this lesson you will be able to:

- [x] Understand the difference between **Project-Wide Instructions** and **Path-Specific Instructions**
- [x] Create and configure `codestudio-instructions.md` for your entire codebase
- [x] Build path-specific instruction files for different directories and file types
- [x] Use frontmatter (`applyTo:`) to scope instructions to specific files
- [x] Structure instructions for maximum clarity and agent compliance
- [x] Validate that agents are actually using your instructions
- [x] Iterate and improve instructions based on real agent behavior

---

## The Problem: "Follow Our Conventions" Doesn't Scale

Picture this scenario:

A developer (or agent) is about to implement a new feature. You tell them:

> "Follow our coding standards, use the same patterns as the rest of the codebase, and don't forget about security."

What happens?

- If it's a human, they scroll through related files, find examples, try to infer patterns
- If it's an AI agent, it **reads** examples in the codebase and tries to infer patterns

Both are **inferring**. This works 70% of the time. The other 30% is inconsistent:

- One module uses custom error classes, another uses exceptions
- One API returns `{ success, data }`, another returns `{ status, payload }`
- One function validates input with a schema, another trusts the caller
- One database query eagerly loads relations, another triggers N+1 problems

The result: code reviews slow down, rework increases, and quality erodes.

!!! danger "The Cost of Implicit Standards"
    - Agents (and junior developers) have to guess
    - More code review cycles (rewrites for style)
    - Inconsistency across the codebase
    - Slow time-to-merge
    - Accumulated technical debt

Custom Instructions solve this by making standards **explicit** and **permanently available** to every agent.

---

## What Are Custom Instructions?

**Custom Instructions** are rules you write once and Code Studio applies automatically to every chat, every agent interaction, and every code generation task.

They encode your team's standards in a format agents can reliably follow:

- **Coding style** — use 2 spaces or 4 spaces, camelCase or snake_case
- **Architecture patterns** — where error handling lives, how to structure modules
- **Security rules** — validate all user input, never log passwords, use parameterized queries
- **Performance guidelines** — max query count per API call, caching strategy
- **Documentation requirements** — every function needs a comment, etc.

### Two Kinds of Instructions

| | **Project-Wide Instructions** | **Path-Specific Instructions** |
|---|---|---|
| **Scope** | Applied to EVERY file, EVERY chat | Applied only to files matching a pattern |
| **File** | `.codestudio/codestudio-instructions.md` | `.codestudio/instructions/*.instructions.md` |
| **Example** | "All TypeScript uses strict types" | "React components use hooks only" |
| **When to use** | Security rules, general conventions | Language/framework-specific rules |

---

## Project-Wide Instructions: codestudio-instructions.md

This is the master file that Code Studio loads for every interaction.

### Structure and Frontmatter

Every Custom Instructions file **must** begin with YAML frontmatter:

```yaml
---
title: My Project Name
description: One-sentence description of what this project is
platform: syncfusion-code-studio
keywords: "comma, separated, keywords"
---
```

!!! warning "Required Frontmatter"
    The `platform: syncfusion-code-studio` is required and must be present in every instructions file. The system will not load instructions without it.

### Creating Your First codestudio-instructions.md

**Location:** `.codestudio/codestudio-instructions.md`

**Template:**

```markdown
---
title: [Project Name]
description: [One-sentence project summary]
platform: syncfusion-code-studio
keywords: "ai, development, automation"
---

# [Project Name] — Code Studio Guidelines

You are an expert AI developer working on [Project Name].

## Project Context

Before working on any task, understand these foundational documents:

- **Product Vision** (see `PRODUCT.md`): [one-sentence summary of what you're building]
- **System Architecture** (see `ARCHITECTURE.md`): [one-sentence summary of how it's structured]
- **Contributing Guidelines** (see `CONTRIBUTING.md`): [one-sentence summary of how you code]

## Development Standards

### Code Style
- **Language:** [TypeScript / Python / Go / etc.]
- **Formatter:** [Prettier / Black / gofmt / etc.]
- **Indentation:** [2 spaces / 4 spaces]
- **Line length:** [80 / 100 / 120 characters]
- **Linter:** [ESLint / Pylint / golangci-lint / etc.]

### Naming Conventions
- **Files:** [camelCase / snake_case / kebab-case]
- **Classes/Types:** PascalCase
- **Functions:** [camelCase / snake_case]
- **Constants:** UPPER_SNAKE_CASE
- **Directories:** [kebab-case] (e.g., `auth-service/`, `user-dashboard/`)
- **Database tables:** lowercase with underscores (e.g., `user_profiles`)

### Module Structure

Each module follows this pattern:

src/modules/[module-name]/
├── index.ts                    # public API exports
├── [module].service.ts         # business logic
├── [module].types.ts           # TypeScript interfaces
├── [module].repository.ts      # database access
├── [module].controller.ts      # HTTP handlers
├── [module].middleware.ts      # middleware (if applicable)
└── __tests__/
    ├── [module].test.ts        # unit tests
    └── [module].integration.test.ts

### Error Handling
- Use [error handling approach: e.g., custom error classes]
- Error class: `src/errors/[ErrorName]Error.ts`
- Pattern: `throw new [ErrorName]Error('message', { context })`
- Always include context: userId, action, resource
- Never log sensitive fields (passwords, tokens)

### Database Access
- Use [ORM: TypeORM / Prisma / SQLAlchemy / etc.]
- Connection file: `src/database/connection.ts`
- Migrations: `db/migrations/`
- Queries: prefer eager loading to avoid N+1
- Complex queries: comment with explanation of joins

### Testing
- Test files colocated with source: `module.ts` + `module.test.ts`
- Test framework: [Jest / Vitest / pytest / etc.]
- Minimum coverage: [80%]
- Required coverage for critical paths (auth, payments): [100%]
- Pattern: Arrange → Act → Assert

describe('[Feature]', () => {
  it('should [expected] when [condition]', () => {
    // Arrange
    const input = ...
    
    // Act
    const result = await function(input)
    
    // Assert
    expect(result).toBe(...)
  })
})

### Security Rules
- ✅ **Validate all user input** — use schema validation (Zod, Joi, Yup)
- ✅ **Never hardcode secrets** — use environment variables
- ✅ **Sanitise HTML output** — prevent XSS attacks
- ✅ **Use parameterized queries** — prevent SQL injection (use ORM)
- ✅ **Apply principle of least privilege** — database roles, API permissions
- ✅ **Hash passwords** — use bcrypt with salt rounds ≥ 12
- ❌ **NEVER commit secrets** — no `.env` files in git
- ❌ **NEVER trust user input** — always validate
- ❌ **NEVER log sensitive data** — no passwords, tokens, API keys

### Performance Guidelines
- **API response times:** target < [200ms] P95
- **Database queries:** max [2] queries per API endpoint (eager load relations)
- **Frontend:** code split by route, lazy load images
- **Caching:** use Redis for frequently accessed data (TTL: [time])
- **Blocking operations:** never block the event loop; use async/await

### Documentation
- Every **public function** has a comment explaining:
  - What it does (one sentence)
  - What inputs it expects and their types
  - What it returns
  - What exceptions it can throw
  - Example usage (if not obvious)

Example for TypeScript:

/**
 * Hashes a user password using bcrypt.
 * @param password - Raw password string (min 8 chars)
 * @returns Promise<string> - Hashed password
 * @throws PasswordValidationError - if password < 8 chars
 * @example const hash = await hashPassword('securePass123')
 */
async function hashPassword(password: string): Promise<string> {
  // implementation
}

### Common Patterns in This Codebase

#### Pattern 1: Service + Repository + Controller
All modules follow this three-layer pattern:
- **Service** (`*.service.ts`): business logic, validation, orchestration
- **Repository** (`*.repository.ts`): database access using ORM
- **Controller** (`*.controller.ts`): HTTP handler, input validation, response formatting

#### Pattern 2: Custom Error Classes
Create errors in `src/errors/`:


export class NotFoundError extends BaseError {
  constructor(resource: string, id: string) {
    super(`${resource} with ID ${id} not found`, 404)
  }
}

#### Pattern 3: Schema Validation
Always validate inputs at the controller/API boundary:


const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8)
})
const validated = schema.parse(req.body)

## Anti-Patterns — Never Do This

- ❌ Use `any` type in TypeScript → Use `unknown` or proper types
- ❌ Mix camelCase and snake_case in the same file
- ❌ Create methods > 50 lines → Extract to smaller functions
- ❌ Write tests with hardcoded data → Use factories/fixtures
- ❌ Skip input validation → Validate at every boundary
- ❌ Use console.log() in production → Use structured logging
- ❌ Create circular dependencies → Refactor to break cycles
- ❌ Write comments that repeat code → Comment the WHY, not the WHAT

## Questions to Ask Yourself

If you're unsure about something:

1. **Does a similar pattern exist in the codebase?** → Find it and follow it
2. **Is there a related module I can reference?** → Look in `src/modules/`
3. **Is this a new pattern?** → Ask the team first (via Slack, PR, etc.)
4. **Are there edge cases I should handle?** → Check related error handling code

## Code Examples by Module

To help you understand these patterns, see:
- Auth service pattern: `src/modules/auth/auth.service.ts`
- API endpoint pattern: `src/modules/users/users.controller.ts`
- Database access pattern: `src/modules/orders/orders.repository.ts`
- Error handling pattern: `src/errors/`
- Testing pattern: `src/modules/payments/__tests__/`

---
```

## Path-Specific Instructions

For more granular control, create path-specific instruction files that apply only to certain directories or file types.

### How Path-Specific Instructions Work

**File:** `.codestudio/instructions/[name].instructions.md`

**Frontmatter:**

```yaml
---
applyTo: "glob pattern matching files"
title: [Title]
description: [Description]
platform: syncfusion-code-studio
---
```

**The `applyTo` field** determines which files this instruction applies to:

| Pattern | Matches |
|---------|---------|
| `src/**/*.tsx` | All React component files (TypeScript JSX) |
| `src/**/*.test.ts` | All test files |
| `src/modules/auth/**` | All files in the auth module |
| `src/**/*.{service,controller}.ts` | Service and controller files |
| `db/migrations/**` | All database migrations |

### Example 1: Frontend-Only Instructions

**File:** `.codestudio/instructions/frontend.instructions.md`

```markdown
---
applyTo: "src/**/*.{tsx,ts}"
title: Frontend Development
description: React component and TypeScript rules for the frontend
platform: syncfusion-code-studio

---

# Frontend Development Guidelines

## React Components

### Component Structure
- Use functional components with hooks (no class components)
- One component per file
- Keep components under 300 lines
- Extract complex logic into custom hooks

### Naming
- Component files: PascalCase (e.g., `UserProfile.tsx`)
- Hook files: `use[Name].ts` (e.g., `useAuth.ts`)
- Utilities: camelCase (e.g., `formatDate.ts`)

### Props and Types

interface Props {
  userId: string
  onUserChange?: (user: User) => void
  isLoading?: boolean
}

export const UserProfile: React.FC<Props> = ({ userId, onUserChange, isLoading }) => {
  // implementation
}


### Accessibility (a11y)
- Every form field has a `<label>` with `htmlFor`
- Images have meaningful `alt` text (not "image" or "pic")
- Icon-only buttons have `aria-label`
- Interactive elements are keyboard accessible
- Use `aria-live` for dynamic content

### Performance
- Memoize callbacks: `const handleClick = useCallback(() => {...}, [deps])`
- Memoize expensive renders: `const Component = React.memo(ComponentInside)`
- Lazy load routes: `const Page = React.lazy(() => import('./Page'))`
- Use `next/image` for image optimization (if using Next.js)

### Styling
- Use TailwindCSS utility classes in `className`
- Global styles: `src/styles/globals.css`
- Component-scoped styles: CSS Modules (`Component.module.css`)
- Never use inline `style={}` for complex styling

### State Management
- Local state: `useState()`
- Side effects: `useEffect()`
- Context for global state: create in `src/context/`
- Redux/Zustand for large state: follow existing patterns

## Common React Patterns

### Custom Hook Pattern

export function useAuth() {
  const [user, setUser] = useState<User | null>(null)
  
  useEffect(() => {
    // fetch user data
  }, [])
  
  return { user, isLoading, error }
}

### Form Component Pattern

interface FormProps {
  onSubmit: (data: FormData) => Promise<void>
}

export const UserForm: React.FC<FormProps> = ({ onSubmit }) => {
  const [errors, setErrors] = useState<ValidationErrors>({})
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    // validate, call onSubmit
  }
  
  return (
    <form onSubmit={handleSubmit}>
      {/* form fields */}
    </form>
  )
}

```

### Example 2: Backend Service Instructions

**File:** `.codestudio/instructions/backend.instructions.md`

```markdown
---
applyTo: "src/**/*.{service,repository,controller}.ts"
title: Backend Architecture
description: Service, repository, and controller patterns
platform: syncfusion-code-studio
---

# Backend Architecture Guidelines

## Service Layer (*.service.ts)

**Responsibility:** Business logic and orchestration

**Pattern:**
export class UserService {
  constructor(
    private userRepository: UserRepository,
    private logger: Logger
  ) {}
  
  async registerUser(email: string, password: string): Promise<User> {
    // Validate
    if (!email.match(/^[^\s@]+@[^\s@]+\.[^\s@]+$/)) {
      throw new InvalidEmailError(email)
    }
    
    // Check if exists
    const existing = await this.userRepository.findByEmail(email)
    if (existing) {
      throw new DuplicateEmailError(email)
    }
    
    // Hash password
    const hashedPassword = await bcrypt.hash(password, 12)
    
    // Create
    const user = await this.userRepository.create({ email, hashedPassword })
    
    this.logger.info('User registered', { userId: user.id })
    return user
  }
}

**Guidelines:**
- Each public method does one thing
- Always validate inputs early
- Log important actions (registration, login, payment)
- Never return sensitive fields (passwords, tokens)
- Throw custom errors for expected failures

## Repository Layer (*.repository.ts)

**Responsibility:** Database access using the ORM

**Pattern:**

export class UserRepository {
  async findByEmail(email: string): Promise<User | null> {
    return db.user.findUnique({ where: { email } })
  }
  
  async findWithOrders(userId: string): Promise<UserWithOrders> {
    // Eager load to prevent N+1
    return db.user.findUnique({
      where: { id: userId },
      include: { orders: true }
    })
  }
}

**Guidelines:**
- Use the ORM ([Prisma / TypeORM / etc.])
- Eager load relations to prevent N+1 queries
- Add indexes to frequently-queried fields
- Comment complex queries

## Controller Layer (*.controller.ts)

**Responsibility:** HTTP request handling and response

**Pattern:**

export class UserController {
  constructor(private userService: UserService) {}
  
  async post(req: Request, res: Response): Promise<void> {
    try {
      // 1. Validate input
      const { email, password } = schema.parse(req.body)
      
      // 2. Call service
      const user = await this.userService.registerUser(email, password)
      
      // 3. Return response
      res.status(201).json({ success: true, data: user })
    } catch (error) {
      // 4. Handle errors
      if (error instanceof InvalidEmailError) {
        res.status(400).json({ success: false, error: 'Invalid email' })
      } else {
        res.status(500).json({ success: false, error: 'Server error' })
      }
    }
  }
}

**Guidelines:**
- Validate ALL input using a schema
- Call the appropriate service method
- Return standardized response format: `{ success: bool, data?: any, error?: string }`
- Use appropriate HTTP status codes: 201 (created), 400 (client error), 500 (server error)

## Error Hierarchy

Create custom errors in `src/errors/`:

// Base error
export class BaseError extends Error {
  constructor(public message: string, public statusCode: number = 500) {
    super(message)
  }
}

// Specific errors
export class InvalidEmailError extends BaseError {
  constructor(email: string) {
    super(`Invalid email: ${email}`, 400)
  }
}

export class DuplicateEmailError extends BaseError {
  constructor(email: string) {
    super(`Email already registered: ${email}`, 409)
  }
}

export class NotFoundError extends BaseError {
  constructor(resource: string, id: string) {
    super(`${resource} not found: ${id}`, 404)
  }
}

Then use in controllers:

catch (error) {
  if (error instanceof BaseError) {
    res.status(error.statusCode).json({ success: false, error: error.message })
  } else {
    res.status(500).json({ success: false, error: 'Unexpected error' })
  }
}

```

### Example 3: Testing Instructions

**File:** `.codestudio/instructions/test.instructions.md`

```markdown
---
applyTo: "src/**/*.test.ts"
title: Testing Standards
description: Unit and integration test patterns
platform: syncfusion-code-studio

---


# Testing Standards

## Test File Structure

Place test files next to source:

src/modules/users/
├── users.service.ts
├── users.test.ts          ← test file for service
├── users.repository.ts
└── users.repository.test.ts ← test file for repository


## Test Pattern: Arrange → Act → Assert

describe('UserService', () => {
  describe('registerUser', () => {
    it('should create a user when email is valid and unique', () => {
      // Arrange: set up test data and mocks
      const userRepo = mock(UserRepository)
      const service = new UserService(userRepo)
      
      // Act: call the function
      const user = await service.registerUser('test@example.com', 'password123')
      
      // Assert: verify the result
      expect(user.email).toBe('test@example.com')
      expect(userRepo.create).toHaveBeenCalledWith(
        expect.objectContaining({ email: 'test@example.com' })
      )
    })
    
    it('should throw when email is already registered', async () => {
      // Arrange
      const userRepo = mock(UserRepository)
      userRepo.findByEmail.mockResolvedValue({ id: '1', email: 'test@example.com' })
      const service = new UserService(userRepo)
      
      // Act & Assert
      await expect(
        service.registerUser('test@example.com', 'password123')
      ).rejects.toThrow(DuplicateEmailError)
    })
  })
})

## Unit vs Integration Tests

**Unit tests** test one function in isolation:
- Mock all dependencies
- Fast to run (< 1s total)
- Test happy path + edge cases + errors

**Integration tests** test a full flow:
- Use real database (or in-memory)
- Slower (< 5s per test)
- Test critical user journeys

// UNIT: test the service in isolation
describe('UserService.registerUser [UNIT]', () => {
  it('should reject weak passwords', () => {
    // mock the repository, test password validation
  })
})

// INTEGRATION: test the full flow
describe('UserService.registerUser [INTEGRATION]', () => {
  it('should save user to database and return correct data', async () => {
    // use real database, verify data persisted
  })
})

## Coverage Requirements

- **Overall:** 80% minimum
- **Critical paths (auth, payments):** 100%
- **Utility functions:** 70% minimum
- **Don't artificially inflate coverage** — focus on quality tests

Run coverage:

npm test -- --coverage

---

```

## Creating Your Custom Instructions Step-by-Step

### Step 1: Create the .codestudio Directory

```bash
mkdir -p .codestudio/instructions
```

### Step 2: Create Project-Wide Instructions

**File:** `.codestudio/codestudio-instructions.md`

Start with the template above, then customize:
- Replace `[Project Name]` with your actual project name
- Update coding standards to match your actual tools and preferences
- Link to your `PRODUCT.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md`
- Add any team-specific patterns you want enforced

### Step 3: Create Path-Specific Instructions

Create at least these three:

1. **Frontend rules** (if applicable)
   - File: `.codestudio/instructions/frontend.instructions.md`
   - `applyTo: "src/**/*.{tsx,ts}"`

2. **Backend rules** (if applicable)
   - File: `.codestudio/instructions/backend.instructions.md`
   - `applyTo: "src/**/*.{service,controller,repository}.ts"`

3. **Test rules**
   - File: `.codestudio/instructions/test.instructions.md`
   - `applyTo: "src/**/*.test.ts"`

### Step 4: Verify Your Setup

Open Code Studio and ask a question related to your codebase:

```
I need to create a new user registration endpoint.
What patterns should I follow?
```

**Expected behavior:**
- The instructions file is referenced
- Agent suggests patterns from your instructions
- Agent mentions your coding standards

**If it doesn't work:**
- Check that frontmatter is valid YAML
- Verify `platform: syncfusion-code-studio` is present
- Check file paths are correct

---

## Validating Your Instructions

How do you know if your instructions are actually being used?

### Test 1: Ask About Coding Style

**Prompt:**
```
I'm about to write a new React component.
What naming convention should I use for the file?
What should the component structure look like?
```

**Expected response:**
- References your instruction file
- Suggests patterns specific to your project
- Mentions your naming conventions

### Test 2: Ask About Architecture

**Prompt:**
```
I need to add a new service layer function.
How should I structure it?
What error handling pattern should I use?
```

**Expected response:**
- References your error handling patterns
- Suggests your service layer structure
- Mentions logging and validation

### Test 3: Ask About Security

**Prompt:**
```
I'm building a form that takes user input.
What security best practices should I follow?
```

**Expected response:**
- References input validation rules
- Mentions your security guidelines
- Suggests using schemas, not trusting user input

---

## Iterating and Improving Instructions

Custom Instructions are **living documents**, not write-once files. As your team learns and evolves, update them.

### When to Update Instructions

| Situation | Action |
|-----------|--------|
| Agent consistently violates a rule | Make the rule more explicit and add an example |
| New pattern emerges in the codebase | Add it to instructions so future work follows it |
| Security vulnerability discovered | Add a specific rule preventing it |
| Performance issue linked to a code pattern | Add performance guideline to instructions |
| Team decision about architecture | Document it in instructions + ARCHITECTURE.md |

### Good Practice: Review Instructions Every Sprint

At the end of each sprint:
1. Look at PRs merged this week
2. Ask: "Did agents follow all the instructions?"
3. If not, why? Make instructions clearer or more specific
4. Update instructions and commit to main branch

---

## Common Mistakes and Fixes

!!! failure "Mistake 1: Instructions Too Vague"
    ❌ **Bad:** "Use consistent naming throughout the project"  
    ✅ **Better:** "Use camelCase for functions and files, PascalCase for components, UPPER_SNAKE_CASE for constants"

!!! failure "Mistake 2: Instructions Out of Sync with Reality"
    ❌ **Bad:** CONTRIBUTING.md says "use 2 spaces" but `.eslintrc` is configured for 4 spaces  
    ✅ **Better:** Update both files to match, or clarify which tool is source of truth

!!! failure "Mistake 3: Path-Specific Instructions Conflict"
    ❌ **Bad:** Two instruction files have `applyTo: "src/**/*.ts"` with contradictory rules  
    ✅ **Better:** Use more specific patterns: `"src/frontend/**/*.tsx"` vs `"src/backend/**/*.ts"`

!!! failure "Mistake 4: No Examples"
    ❌ **Bad:** "Use custom error classes"  
    ✅ **Better:** Show exactly how to create and throw them with a code example

!!! failure "Mistake 5: Instructions Too Long"
    ❌ **Bad:** 5000-word instruction file  
    ✅ **Better:** Keep project-wide instructions focused; link to detailed docs for complex topics

---

## Directory Structure After This Lesson

Your `.codestudio/` folder should now look like:

```
.codestudio/
├── codestudio-instructions.md                    # Project-wide rules
├── instructions/
│   ├── frontend.instructions.md                  # React/TypeScript rules
│   ├── backend.instructions.md                   # Service/Repository/Controller rules
│   ├── test.instructions.md                      # Unit/Integration test rules
│   └── database.instructions.md                  # (optional) Database/SQL rules
└── agents/                                       # (from Lesson 2)
    ├── plan.agent.md
    └── coder.agent.md
```

Plus in your repo root:
```
├── PRODUCT.md                                    # Product vision (from Lesson 2)
├── ARCHITECTURE.md                               # System design (from Lesson 2)
├── CONTRIBUTING.md                               # Developer guide (from Lesson 2)
└── .codestudio/                                  # Configuration directory
```

---

## Hands-On Exercise: Build Your Custom Instructions

**Time: 45 minutes**

### Part 1: Project-Wide Instructions (15 min)

1. Create `.codestudio/codestudio-instructions.md`
2. Fill in:
   - Your project name and description
   - Your actual tech stack (languages, frameworks, tools)
   - Your coding style (indentation, line length, formatter)
   - Your naming conventions (files, functions, classes)
   - Your module structure
   - Your error handling approach
3. Link to `PRODUCT.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md`

### Part 2: Frontend Instructions (10 min)

1. Create `.codestudio/instructions/frontend.instructions.md`
2. If using React: component structure, hooks patterns, accessibility rules
3. If using Vue: component structure, composables, styling approach
4. If using vanilla JS: module pattern, bundling approach

### Part 3: Backend Instructions (10 min)

1. Create `.codestudio/instructions/backend.instructions.md`
2. Service layer: business logic pattern
3. Repository layer: database access pattern
4. Controller layer: API handling pattern
5. Error handling hierarchy

### Part 4: Test Instructions (5 min)

1. Create `.codestudio/instructions/test.instructions.md`
2. Test file organization
3. Arrange → Act → Assert pattern
4. Coverage requirements

### Part 5: Validation (5 min)

1. Open Code Studio
2. Ask: "How should I structure a new service module?"
3. Verify your instructions are referenced
4. Refine any unclear rules

---

## Lesson Summary

!!! success "Key Takeaways from Lesson 3"
    1. **Custom Instructions encode team standards** in a format agents reliably follow.
    2. **Project-wide instructions** (`codestudio-instructions.md`) apply to every chat and agent.
    3. **Path-specific instructions** (`.codestudio/instructions/*.instructions.md`) apply to specific file types or directories.
    4. **All instructions files require frontmatter** with `platform: syncfusion-code-studio`.
    5. **Good instructions are specific** — not "use consistent naming" but "use camelCase for functions and PascalCase for components".
    6. **Instructions should include examples** — "here's how to throw an error" is better than "throw custom errors".
    7. **Validate that agents actually use your instructions** by asking questions.
    8. **Update instructions regularly** as your codebase and team evolve.

---

## Next Steps

- **Lesson 4** builds on this foundation by creating specialized agents for different roles (Plan Agent, Coder Agent, Test Agent, Review Agent, PR Agent)
- Before moving on, ensure agents are actually following your custom instructions — test them!

---

<div class="next-lesson">
  <a href="../lesson-02-repo-structure/">← Lesson 2: Structuring Your Repo for AI Agents</a>
  <a href="../lesson-04-agent-ecosystem/">Lesson 4: Building Your Agent Ecosystem →</a>
</div>
