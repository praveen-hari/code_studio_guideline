# Lesson 7 — Autonomous Test Generation & Maintenance

<div class="lesson-hero">
  <h1>🧪 Test Agents: Generate, Maintain & Deploy Comprehensive Tests</h1>
  <p>Agents that write tests catch regressions before they happen. Learn how to use the Test Agent to generate unit, integration, and E2E tests automatically—and keep them in sync as code evolves.</p>
</div>

<div class="lesson-meta">
  <span>⏱ Reading time: ~50 minutes</span>
  <span>🎯 Pillar: Governance & Quality Gates</span>
  <span>🔧 Code Studio Features: Custom Agents, Test Generation, CI/CD Integration</span>
  <span>📦 Prerequisites: Lessons 0-6</span>
</div>

---

## What You Will Learn

By the end of this lesson you will be able to:

- [x] Understand why **comprehensive testing matters for AI-driven development**
- [x] Design a **test strategy** that agents can implement
- [x] Use the **Test Agent** to generate unit, integration, and E2E tests
- [x] Set up **test frameworks** for JavaScript, Python, Go, Java, and C#
- [x] Implement **coverage gates** that block risky merges
- [x] Maintain tests as **code evolves**
- [x] Detect and fix **flaky tests** automatically
- [x] Deploy tests in a **CI/CD pipeline**
- [x] Integrate testing into your **agent ecosystem**

---

## The Test Problem: Who Watches the Watchers?

### The Scenario

**Day 1:** Coder Agent implements a new payment feature. Tests pass. PR merged.

**Day 3:** Customer reports: "My payment info is deleted after I update my address." 

**Day 4:** Debugging reveals: Coder Agent's code had a bug—it deleted payment info when updating address (an unrelated table). Tests didn't catch it because **Coder Agent didn't think to test that edge case**.

**Result:** Production incident, customer data loss, emergency hotfix.

### Why This Happens

Agents write code fast. But agents also:
- Miss edge cases (things that don't occur to an AI without specific guidance)
- Don't think about backwards compatibility (old data formats breaking)
- Don't consider performance impacts (queries getting slower)
- Don't test error paths (what happens when the database is down?)

### The Solution: Test Agent

A specialized agent that:
1. **Reads the code** and specification
2. **Generates comprehensive tests** covering:
   - Happy paths (things work as expected)
   - Edge cases (unusual inputs, boundary conditions)
   - Error cases (what breaks and how to handle it)
   - Performance cases (doesn't get too slow)
3. **Runs tests** on every code change
4. **Maintains tests** as code evolves
5. **Detects flaky tests** (tests that fail randomly)

---

## Test Strategy: The Pyramid

### The Testing Pyramid

```
        /\
       /  \  E2E Tests (10%)
      /────\  "Does the whole workflow work?"
     /      \
    /────────\  Integration Tests (30%)
   /          \ "Do components talk correctly?"
  /────────────\
 /              \  Unit Tests (60%)
/________________\ "Does this function work?"
```

Each level:

| Level | Scope | Speed | Cost | Tool | Example |
|-------|-------|-------|------|------|---------|
| **Unit** | Single function | < 1ms | Cheapest | Jest, pytest, xUnit | `calculateTotal()` returns correct sum |
| **Integration** | Multiple services | 10-100ms | Medium | Supertest, pytest, xUnit | Auth service + DB work together |
| **E2E** | Full workflow | 1-10s | Expensive | Cypress, Selenium, Playwright | User signup → login → purchase flow |

### Coverage Targets

```
├─ 80% overall code coverage (minimum for production)
├─ 100% coverage for critical paths:
│  ├─ Payment processing
│  ├─ User authentication
│  ├─ Data deletion (irreversible operations)
│  └─ Error handlers
└─ 50%+ coverage for utilities (nice-to-have)
```

---

## The Test Agent: Complete Definition

### What It Does

The Test Agent:
1. Analyzes function/module specifications
2. Generates test cases for happy paths, edge cases, errors
3. Creates fixtures and mocks for dependencies
4. Runs tests and reports coverage
5. Detects and flags flaky tests
6. Maintains tests as code changes

### Test Agent Definition

**File:** `.codestudio/agents/tester.agent.md`

```yaml
---
name: Test Agent
description: Generate comprehensive unit, integration, and E2E tests with full coverage reporting
model: Claude Sonnet 4.5
tools:
  - read
  - edit/createDirectory
  - edit/createFile
  - edit/editFiles
  - search
  - agent
handoffs:
  - label: Fix Failing Tests
    agent: coder
    prompt: Review failing tests and fix the implementation to pass them
    send: false
  - label: Refactor Tests
    agent: edit
    prompt: Improve test readability, reduce duplication, add better assertions
    send: false
---

# Test Agent

You are an expert software testing specialist. Your mission is to generate comprehensive, maintainable tests that catch bugs before they reach production.

## Core Output

* **All test files must be in the standard test directory for the language:**
  * JavaScript: `src/__tests__/` or `tests/`
  * Python: `tests/` or `src/tests/`
  * Go: `*_test.go` in same package
  * Java: `src/test/java/`
  * C#: `[Project].Tests/`
* **Tests must be language-appropriate and runnable:**
  * Use native testing framework (Jest, pytest, xUnit, etc.)
  * Include fixtures, mocks, and setup/teardown
* **Coverage must be measured and reported**
* **Tests must be maintainable** with clear naming and documentation

## Your Workflow

### Stage 1: Analyze the Code

1. Read the source code file or function
2. Understand:
   - What does this code do?
   - What are the inputs and outputs?
   - What can go wrong?
   - What are the edge cases?

### Stage 2: Identify Test Cases

For each function/module, create test cases for:

**Happy Path (normal operation):**

Input: Valid data
Expected: Correct output
Example: calculateTotal([10, 20, 30]) → 60


**Edge Cases (boundary conditions):**

Input: Empty list
Expected: Handle gracefully (0 or error)

Input: Negative numbers
Expected: Handle as valid or reject

Input: Very large numbers
Expected: No overflow/precision loss


**Error Cases (things that break):**

Input: null/undefined
Expected: Clear error message

Input: Wrong data type
Expected: Type error or coercion

Input: External service down
Expected: Graceful degradation


**Performance Cases (timing matters):**

Input: 1,000,000 items
Expected: Completes in < 5 seconds


### Stage 3: Write Test Cases

Use the framework for the language:

**JavaScript (Jest):**

describe('calculateTotal', () => {
  it('sums array of numbers', () => {
    expect(calculateTotal([10, 20, 30])).toBe(60);
  });

  it('handles empty array', () => {
    expect(calculateTotal([])).toBe(0);
  });

  it('throws on invalid input', () => {
    expect(() => calculateTotal(null)).toThrow('Array required');
  });
});


**Python (pytest):**

def test_calculate_total_sums_numbers():
    assert calculate_total([10, 20, 30]) == 60

def test_calculate_total_empty_array():
    assert calculate_total([]) == 0

def test_calculate_total_throws_on_invalid():
    with pytest.raises(TypeError):
        calculate_total(None)


**Go (testing):**

func TestCalculateTotal(t *testing.T) {
  result := CalculateTotal([]int{10, 20, 30})
  if result != 60 {
    t.Errorf("expected 60, got %d", result)
  }
}


**Java (JUnit):**

@Test
public void testCalculateTotalSumsNumbers() {
  assertEquals(60, calculator.calculateTotal(Arrays.asList(10, 20, 30)));
}


**C# (xUnit):**

[Fact]
public void CalculateTotal_SumsNumbers() {
  var result = _calculator.CalculateTotal(new[] { 10, 20, 30 });
  Assert.Equal(60, result);
}


### Stage 4: Create Fixtures and Mocks

For tests that depend on external services (databases, APIs):

**Python (pytest fixtures):**

@pytest.fixture
def mock_db():
    db = MagicMock()
    db.query.return_value = [{"id": 1, "name": "Alice"}]
    return db

def test_get_user(mock_db):
    user = get_user(1, mock_db)
    assert user['name'] == 'Alice'


**JavaScript (Jest mocks):**

jest.mock('../database');
import { getUser } from '../user';

describe('getUser', () => {
  it('fetches user from database', () => {
    database.query.mockResolvedValue([{ id: 1, name: 'Alice' }]);
    const user = await getUser(1);
    expect(user.name).toBe('Alice');
  });
});


**C# (Moq):**

[Fact]
public void GetUser_ReturnsUserFromDatabase() {
  var mockDb = new Mock<IDatabase>();
  mockDb.Setup(d => d.Query(It.IsAny<string>()))
    .Returns(new[] { new User { Id = 1, Name = "Alice" } });
  
  var service = new UserService(mockDb.Object);
  var user = service.GetUser(1);
  
  Assert.Equal("Alice", user.Name);
}


### Stage 5: Run Tests and Measure Coverage

Commands by language:

**JavaScript:**

npm test -- --coverage


**Python:**

pytest --cov=src --cov-report=html


**Go:**
go test -cover ./...


**Java:**
mvn test jacoco:report


**C#:**
dotnet test /p:CollectCoverage=true


### Stage 6: Report Results

Output:

✅ 145 tests passed
❌ 3 tests failed
⏭️ 2 tests skipped
📊 Coverage: 82% (target: 80%)
⚠️ 2 flaky tests detected (fail randomly)

```

## Test Frameworks by Language

Complete setup and commands:

### JavaScript: Jest

**Setup:**
```bash
npm install --save-dev jest @testing-library/react
npx jest --init
```

**jest.config.js:**
```javascript
module.exports = {
  testEnvironment: 'node',
  collectCoverage: true,
  coveragePathIgnorePatterns: ['/node_modules/'],
  coverageThreshold: {
    global: { branches: 80, functions: 80, lines: 80, statements: 80 }
  }
};
```

**Run tests:**
```bash
npm test                      # Run all tests
npm test -- --coverage       # With coverage report
npm test -- --watch          # Watch mode (re-run on changes)
npm test -- auth.test.js     # Single file
```

### Python: pytest

**Setup:**
```bash
pip install pytest pytest-cov pytest-mock
```

**pytest.ini:**
```ini
[pytest]
testpaths = tests
python_files = test_*.py
addopts = --cov=src --cov-report=html
```

**Run tests:**
```bash
pytest                        # All tests
pytest -v                     # Verbose
pytest --cov=src             # With coverage
pytest tests/test_auth.py    # Single file
pytest -k "login"            # Tests matching pattern
```

### Go: testing

**Built-in, no install needed.**

**Commands:**
```bash
go test ./...                 # All tests
go test -v ./...             # Verbose
go test -cover ./...         # With coverage
go test -race ./...          # Detect race conditions
go test -coverprofile=c.out ./...
go tool cover -html=c.out    # HTML coverage report
```

### Java: JUnit + Maven

**Setup:**
```bash
# In pom.xml
<dependency>
  <groupId>junit</groupId>
  <artifactId>junit</artifactId>
  <version>4.13.2</version>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.mockito</groupId>
  <artifactId>mockito-core</artifactId>
  <version>5.0.1</version>
  <scope>test</scope>
</dependency>
```

**Commands:**
```bash
mvn test                      # Run all tests
mvn test -Dtest=AuthTest     # Single test class
mvn test jacoco:report       # Coverage report
```

### C#: xUnit / NUnit

**Setup:**
```bash
dotnet new xunit -n MyProject.Tests
dotnet add package Moq
dotnet add package xunit.runner.visualstudio
```

**Sample test file:**
```csharp
using Xunit;
using Moq;

public class AuthServiceTests {
  [Fact]
  public void Login_ValidCredentials_ReturnsToken() {
    // Arrange
    var mockDb = new Mock<IDatabase>();
    var service = new AuthService(mockDb.Object);
    
    // Act
    var token = service.Login("user@test.com", "password123");
    
    // Assert
    Assert.NotNull(token);
  }
}
```

**Commands:**
```bash
dotnet test                        # Run all tests
dotnet test --verbosity detailed  # Verbose
dotnet test /p:CollectCoverage=true  # Coverage
dotnet test --filter "FullyQualifiedName~Login"  # Pattern
```

---

## Real Example: E-Commerce Auth Service Tests

### Source Code

**File:** `src/auth/auth.service.ts`

```typescript
export class AuthService {
  constructor(private db: Database) {}

  async signup(email: string, password: string): Promise<string> {
    if (!email || !password) throw new Error('Email and password required');
    const existing = await this.db.findUser(email);
    if (existing) throw new Error('User already exists');
    
    const hashedPwd = await hashPassword(password);
    const user = await this.db.createUser(email, hashedPwd);
    return generateToken(user.id);
  }

  async login(email: string, password: string): Promise<string> {
    const user = await this.db.findUser(email);
    if (!user) throw new Error('User not found');
    
    const valid = await comparePassword(password, user.password);
    if (!valid) throw new Error('Invalid password');
    
    return generateToken(user.id);
  }

  async logout(token: string): Promise<void> {
    await this.db.revokeToken(token);
  }
}
```

### Generated Tests (JavaScript/Jest)

**File:** `src/__tests__/auth.service.test.ts`

```typescript
import { AuthService } from '../auth.service';

describe('AuthService', () => {
  let authService: AuthService;
  let mockDb: any;

  beforeEach(() => {
    // Setup mock database
    mockDb = {
      findUser: jest.fn(),
      createUser: jest.fn(),
      revokeToken: jest.fn()
    };
    authService = new AuthService(mockDb);
  });

  describe('signup', () => {
    it('creates new user with valid credentials', async () => {
      mockDb.findUser.mockResolvedValue(null);
      mockDb.createUser.mockResolvedValue({ id: '123', email: 'alice@test.com' });

      const token = await authService.signup('alice@test.com', 'secure123');

      expect(token).toBeTruthy();
      expect(mockDb.createUser).toHaveBeenCalled();
    });

    it('throws error if email missing', async () => {
      await expect(authService.signup('', 'password')).rejects.toThrow('Email and password required');
    });

    it('throws error if user already exists', async () => {
      mockDb.findUser.mockResolvedValue({ id: '123', email: 'alice@test.com' });

      await expect(authService.signup('alice@test.com', 'secure123'))
        .rejects.toThrow('User already exists');
    });
  });

  describe('login', () => {
    it('returns token for valid credentials', async () => {
      mockDb.findUser.mockResolvedValue({
        id: '123',
        email: 'alice@test.com',
        password: '$hashed$'
      });

      const token = await authService.login('alice@test.com', 'secure123');

      expect(token).toBeTruthy();
    });

    it('throws error if user not found', async () => {
      mockDb.findUser.mockResolvedValue(null);

      await expect(authService.login('unknown@test.com', 'password'))
        .rejects.toThrow('User not found');
    });

    it('throws error for wrong password', async () => {
      mockDb.findUser.mockResolvedValue({
        id: '123',
        email: 'alice@test.com',
        password: '$hashed_wrong$'
      });

      await expect(authService.login('alice@test.com', 'wrongpassword'))
        .rejects.toThrow('Invalid password');
    });
  });

  describe('logout', () => {
    it('revokes token', async () => {
      await authService.logout('token123');

      expect(mockDb.revokeToken).toHaveBeenCalledWith('token123');
    });
  });
});
```

**Run tests:**
```bash
npm test -- auth.service.test.ts --coverage
```

**Output:**
```
PASS  src/__tests__/auth.service.test.ts
  AuthService
    signup
      ✓ creates new user with valid credentials (45ms)
      ✓ throws error if email missing (2ms)
      ✓ throws error if user already exists (3ms)
    login
      ✓ returns token for valid credentials (48ms)
      ✓ throws error if user not found (2ms)
      ✓ throws error for wrong password (3ms)
    logout
      ✓ revokes token (2ms)

Test Suites: 1 passed, 1 total
Tests:       7 passed, 7 total
Time:        2.341 s
Coverage: 95% (lines), 92% (branches)
```

---

## Test Maintenance: Keeping Tests in Sync

### The Problem

You've got great tests. Then code changes:

```typescript
// BEFORE
async login(email: string, password: string): Promise<string> {
  // ... validation ...
  return generateToken(user.id);
}

// AFTER (new feature: 2FA)
async login(email: string, password: string, twoFactorCode?: string): Promise<string> {
  // ... validation ...
  if (user.twoFactorEnabled && !twoFactorCode) throw new Error('2FA code required');
  if (twoFactorCode && !validateTwoFactorCode(twoFactorCode, user.secret)) {
    throw new Error('Invalid 2FA code');
  }
  return generateToken(user.id);
}
```

**Old tests still pass**, but they're incomplete. They don't test 2FA. Test Agent fixes this.

### Test Agent Maintenance Workflow

```
Code changes by Coder Agent
  ↓
Test Agent triggered
  ↓
1. Analyzes changed functions
2. Finds tests for those functions
3. Checks: Do tests cover new code paths?
4. If NO: Generates new test cases
5. Runs all tests
6. If FAIL: Reports which tests failed
7. Updates test documentation
  ↓
Test report sent to Review Agent
```

### Running Maintenance Workflow

**Prompt to Test Agent:**

```
Review the recent changes to the authentication module and:
1. Identify any new code paths (e.g., 2FA handling)
2. Check current tests for coverage of these paths
3. Generate new test cases for uncovered paths
4. Run full test suite
5. Report any failing tests and recommend fixes
```

**Test Agent Response:**

```
✅ Analysis complete

📝 Changes detected:
  - New parameter: twoFactorCode (optional)
  - New validation: twoFactorEnabled check
  - New error: "2FA code required"
  - New function: validateTwoFactorCode()

❌ Coverage gaps:
  1. Missing test: login with 2FA enabled but no code
  2. Missing test: login with invalid 2FA code
  3. Missing test: login without 2FA (backwards compat)

🆕 New tests generated:
  [Created 3 new test cases in auth.service.test.ts]

🏃 Test run:
  ✅ All 10 tests passed
  📊 Coverage: 97% (up from 95%)
```

---

## Detecting & Fixing Flaky Tests

### What's a Flaky Test?

A test that **sometimes passes, sometimes fails** without code changes.

**Example:**

```javascript
it('fetches user within 100ms', async () => {
  const start = Date.now();
  const user = await fetchUser(1);
  const elapsed = Date.now() - start;
  expect(elapsed).toBeLessThan(100);  // ❌ FLAKY!
});
```

This test might fail when the server is slow or the network is congested—not because the code is wrong.

### Detection

```bash
npm test -- --runInBand --detectFlaky
```

Output:
```
⚠️ Flaky test detected: "fetches user within 100ms"
  Pass rate: 7/10 (70%)
  Failure pattern: Happens during high system load
```

### Fixing

**Remove arbitrary time limits:**

```javascript
// ❌ FLAKY
expect(elapsed).toBeLessThan(100);

// ✅ BETTER
expect(user).toBeDefined();
expect(user.id).toBe(1);
```

**Use proper async/await:**

```javascript
// ❌ FLAKY
setTimeout(() => { /* test */ }, Math.random() * 1000);

// ✅ BETTER
await someAsyncOperation();
```

---

## CI/CD Integration: Automated Testing

### GitHub Actions Workflow

**File:** `.github/workflows/test.yml`

```yaml
name: Test Suite

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        node-version: [18.x, 20.x]
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: ${{ matrix.node-version }}
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test -- --coverage
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json
      
      - name: Check coverage threshold
        run: |
          COVERAGE=$(grep -oP '"lines":\s*\K[^,]*' coverage/coverage-summary.json)
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "❌ Coverage ${COVERAGE}% below 80% threshold"
            exit 1
          fi
          echo "✅ Coverage ${COVERAGE}% meets threshold"
```

### Coverage Gates

Block merges if coverage drops:

```yaml
- name: Block merge if coverage drops
  run: |
    CURRENT=$(cat coverage/coverage-summary.json | grep -oP '"lines":\s*\K[^,]*')
    MAIN_COVERAGE=$(curl https://coverage-report.mycompany.com/main.json | grep -oP '"lines":\s*\K[^,]*')
    
    if (( $(echo "$CURRENT < $MAIN_COVERAGE" | bc -l) )); then
      echo "❌ Coverage dropped from ${MAIN_COVERAGE}% to ${CURRENT}%"
      exit 1
    fi
```

---

## Integration with Agent Ecosystem

### Full Testing Workflow

```
┌─────────────────────────────────────────────┐
│       Development Workflow                   │
└─────────────────────────────────────────────┘

  Feature request approved
         ↓
  🤖 Coder Agent implements
         ↓
  🤖 Test Agent generates tests
         ↓
  ✅ Tests pass (all coverage gates met)
         ↓
  🤖 Review Agent checks quality
         ↓
  ✅ Code review approved
         ↓
  🤖 PR Agent creates PR (with test results)
         ↓
  Human reviews PR + test report
         ↓
  Merged to main
         ↓
  GitHub Actions runs full suite
         ↓
  ✅ All tests pass
         ↓
  Deployment to staging
```

### Handoffs Between Agents

**Coder Agent → Test Agent:**

```
"Code implementation complete. Generate comprehensive tests:
- Unit tests for calculateOrder() function
- Integration tests for order + payment interaction  
- Coverage target: 85%+
- Run tests and report results"
```

**Test Agent → Coder Agent (if tests fail):**

```
"3 tests failed. Review failures:
1. test_order_with_zero_items - Should reject empty orders
2. test_payment_processor_timeout - Should retry on timeout
3. test_inventory_deduction - Should validate stock before deduction

Please fix the implementation to pass these tests."
```

**Test Agent → Review Agent:**

```
"Testing complete:
✅ 142 tests passed
❌ 0 tests failed
📊 Coverage: 87% (target: 85%)
⚠️ 1 flaky test detected: test_email_send_speed (needs fixing)
✅ All coverage gates met"
```

---

## Hands-On Exercise: Build Your Test Suite (120 minutes)

### Part 1: Choose Language & Framework (15 min)

Pick your primary language:
- JavaScript → Jest
- Python → pytest  
- Go → testing
- Java → JUnit
- C# → xUnit

Install testing framework:
```bash
# JavaScript
npm install --save-dev jest

# Python
pip install pytest pytest-cov

# Go
# (built-in)

# Java
# (add to pom.xml)

# C#
dotnet new xunit -n MyProject.Tests
```

### Part 2: Create Test Agent (20 min)

1. Create `.codestudio/agents/tester.agent.md` with definition from this lesson
2. Customize for your language (add language-specific examples)
3. Configure in Code Studio

### Part 3: Generate Tests (40 min)

1. Pick a module/service (e.g., auth, payment, inventory)
2. Activate Test Agent
3. Prompt: "Generate comprehensive unit and integration tests for [module]. Target 85%+ coverage. Use [language] [framework]. Include happy path, edge cases, and error cases."
4. Test Agent generates tests in standard location

### Part 4: Run & Measure (30 min)

1. Run tests: `npm test --coverage` (or language equivalent)
2. Check coverage report
3. Fix any failing tests
4. Verify coverage meets 85% target

### Part 5: Setup CI/CD (15 min)

1. Create `.github/workflows/test.yml` with workflow from this lesson
2. Push to GitHub
3. Verify GitHub Actions runs tests automatically
4. Check coverage report in PR

---

## Lesson Summary

!!! success "Key Takeaways from Lesson 7"
    1. **Test pyramid:** 60% unit, 30% integration, 10% E2E tests.
    2. **Coverage targets:** 80% minimum for production, 100% for critical paths.
    3. **Test Agent** generates unit, integration, and E2E tests automatically.
    4. **Frameworks:** Jest (JS), pytest (Python), testing (Go), JUnit (Java), xUnit (C#).
    5. **Fixtures & mocks** isolate units under test from dependencies.
    6. **Test maintenance** keeps tests in sync as code evolves.
    7. **Flaky tests** are tests that fail randomly (not bugs, but test quality issues).
    8. **Coverage gates** block merges if coverage drops or falls below threshold.
    9. **CI/CD integration** runs tests automatically on every push and PR.
    10. **Test handoffs** between agents: Coder → Test → Review → PR.
    11. **Language diversity:** Tests must match language conventions (not one-size-fits-all).
    12. **Quality focus:** Good tests catch bugs early, before they reach customers.

---

## Next Steps

- **Lesson 8** focuses on **Governance: Human-in-the-Loop Design** — How to add guardrails, approval workflows, and safety checks
- Before moving on, ensure:
  - ✅ Test framework installed and working
  - ✅ Test Agent generates tests without errors
  - ✅ Coverage meets 80%+ threshold
  - ✅ CI/CD pipeline runs tests automatically

---

<div class="next-lesson">
  <a href="../lesson-06-ai-readable-docs/">← Lesson 6: AI-Readable Docs</a>
  <a href="../lesson-08-governance/">Lesson 8: Governance & Human-in-the-Loop →</a>
</div>
