# Lesson 5 — MCP Integrations: Connecting Agents to Azure DevOps & Gitea

<div class="lesson-hero">
  <h1>🔗 MCP Servers: Integrating Agents with Enterprise Tools</h1>
  <p>Connect your agents to Azure DevOps for work item management and Gitea for code hosting. Enable agents to read tickets, create branches, manage pull requests, and link commits to work items.</p>
</div>

<div class="lesson-meta">
  <span>⏱ Reading time: ~45 minutes</span>
  <span>🎯 Pillar: Agent Ecosystem (continuation)</span>
  <span>🔧 Code Studio Features: MCP Servers, Agent Tool Integration, External APIs</span>
  <span>📦 Prerequisites: Lessons 0-4</span>
</div>

---

## What You Will Learn

By the end of this lesson you will be able to:

- [x] Understand what MCP (Model Context Protocol) is and why it matters
- [x] Configure the Azure DevOps MCP Server for work item management
- [x] Configure the Gitea MCP Server for repository and PR management
- [x] Connect agents to external services via MCP
- [x] Build end-to-end workflows that span Azure DevOps and Gitea
- [x] Manage security and API tokens for external integrations
- [x] Troubleshoot MCP connection issues
- [x] Extend automation with Slack notifications

---

## The Problem: Agents Working in Silos

From Lesson 4, you have specialized agents working beautifully together **locally**:

```
Coder Agent writes code → Test Agent validates → Review Agent checks → PR Agent creates PR
```

But there's a **critical gap**: none of these agents can read work items from Azure DevOps or manage repositories in Gitea. Work still flows manually:

```
Work item in Azure DevOps
    ↓ (manual) 
Developer reads ticket
    ↓ (manual)
Developer opens Code Studio
    ↓ (manual)
Plan Agent plans (reads from description)
    ↓
Coder Agent implements
    ↓ (manual)
Developer updates work item status
    ↓ (manual)
Developer manages PR in Gitea
```

**The cost:** Manual handoffs, context switching, work item status falling out of sync, PRs not linked to tickets.

### What MCP Changes

With MCP servers, the entire workflow becomes **automated**:

```
Work item created in Azure DevOps
    ↓ (agent reads via MCP)
Plan Agent reads ticket
    ↓
Coder Agent creates Gitea branch (via MCP)
    ↓
Coder implements and pushes
    ↓
PR Agent creates PR in Gitea (via MCP)
    ↓
Agent links commit to work item (via MCP)
    ↓
Agent updates work item status to "Done" (via MCP)
```

**Zero manual handoffs. Full traceability. Complete automation.**

---

## What Is MCP (Model Context Protocol)?

**MCP** is a standardized protocol that lets AI agents (and humans) interact with external services.

Think of it as a **bridge** between Code Studio agents and external tools:

```
┌────────────────────────────────────────────────────┐
│                  Code Studio Agents                │
│  (Plan, Coder, Test, Review, PR)                   │
└────────────────┬─────────────────────────────────┘
                 │ (MCP Protocol)
                 ▼
        ┌─────────────────┐
        │  MCP Servers    │
        ├─────────────────┤
        │ • Azure DevOps  │
        │ • Gitea         │
        │ • Slack         │
        └─────────────────┘
                 │
    ┌────────────┼────────────┐
    ▼            ▼            ▼
┌────────┐ ┌────────┐ ┌────────┐
│ Azure  │ │ Gitea  │ │ Slack  │
│ DevOps │ │ Instance   │ │ Workspace │
└────────┘ └────────┘ └────────┘
```

### How MCP Works

1. **Server** (e.g., Azure DevOps MCP) exposes **tools** (functions agents can call)
2. **Agent** requests a tool: "Get work item #1247"
3. **MCP translates** the request into an API call to Azure DevOps
4. **Result returned** to the agent as structured data
5. **Agent continues** with the information

---

## MCP Server Architecture

Each MCP server defines:

| Component | Purpose | Example |
|-----------|---------|---------|
| **Tools** | Functions agents can invoke | `mcp_ado_wit_get_work_item`, `gitea/create_pull_request` |
| **Resources** | Data the server can access | Work items, repositories, branches |
| **Configuration** | How to connect (URL, tokens) | Azure DevOps org, Gitea instance URL |
| **Error handling** | What happens if an API call fails | Retry logic, permission errors |

---

## Setting Up MCP Servers: The Configuration File

MCP servers are configured in a central location:

**File:** `.codestudio/mcp/config.json` (or Code Studio settings)

**Template:**

```json
{
  "mcpServers": {
    "azure-devops": {
      "command": "npx",
      "args": ["-y", "@microsoft/azure-devops-mcp"],
      "env": {
        "AZURE_DEVOPS_ORG": "your-org-name",
        "AZURE_DEVOPS_PAT": "your-personal-access-token"
      }
    },
    "gitea": {
      "command": "gitea-mcp",
      "args": ["-t", "stdio"],
      "env": {
        "GITEA_ACCESS_TOKEN": "your-gitea-token",
        "GITEA_HOST": "https://your-gitea-instance.com"
      }
    },
    "slack": {
      "command": "npx",
      "args": ["-y", "@ai-town/slack-mcp"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-your-slack-token"
      }
    }
  }
}
```

### Important: Never Hardcode Secrets

Always use **environment variables** for sensitive data:

```json
{
  "env": {
    "AZURE_DEVOPS_PAT": "${process.env.AZURE_DEVOPS_PAT}"
  }
}
```

Then set the environment variable before running:

```bash
export AZURE_DEVOPS_PAT="your-token-here"
code  # Launch Code Studio with the token available
```

---

## Azure DevOps MCP Server: Enterprise Work Item Management

The **Azure DevOps MCP Server** enables agents to:
- Read work items (user stories, bugs, tasks)
- Query iterations/sprints
- Update work item status and fields
- Link commits and PRs to work items
- Create new work items
- Manage test plans and results

### Supported Tools by Category

#### Work Items (Core Operations)

| Tool | Purpose |
|------|---------|
| `mcp_ado_wit_get_work_item` | Get a work item by ID |
| `mcp_ado_wit_create_work_item` | Create a new work item |
| `mcp_ado_wit_update_work_item` | Update fields of a work item |
| `mcp_ado_wit_add_work_item_comment` | Add comment to a work item |
| `mcp_ado_wit_my_work_items` | List work items assigned to me |
| `mcp_ado_wit_get_work_items_for_iteration` | Get work items in a sprint |

#### Artifacts & Linking

| Tool | Purpose |
|------|---------|
| `mcp_ado_wit_add_artifact_link` | Link commit, branch, PR, or build to work item |
| `mcp_ado_wit_link_work_item_to_pull_request` | Link work item to PR |

#### Repositories & Branches

| Tool | Purpose |
|------|---------|
| `mcp_ado_repo_create_branch` | Create a new branch |
| `mcp_ado_repo_list_branches_by_repo` | List branches |
| `mcp_ado_repo_search_commits` | Search commits |

#### Iterations & Planning

| Tool | Purpose |
|------|---------|
| `mcp_ado_work_list_iterations` | List all sprints/iterations |
| `mcp_ado_work_list_team_iterations` | List team's iterations |
| `mcp_ado_work_get_iteration_capacities` | Get team capacity |

#### Pipelines & CI/CD

| Tool | Purpose |
|------|---------|
| `mcp_ado_pipelines_run_pipeline` | Trigger a pipeline |
| `mcp_ado_pipelines_get_build_status` | Get build status |
| `mcp_ado_pipelines_get_build_log` | Retrieve build logs |

#### Pull Requests

| Tool | Purpose |
|------|---------|
| `mcp_ado_repo_create_pull_request` | Create a PR |
| `mcp_ado_repo_update_pull_request` | Update PR (status, title, etc.) |
| `mcp_ado_repo_update_pull_request_reviewers` | Add/remove reviewers |

### Configuring Azure DevOps MCP

**Step 1: Get a Personal Access Token (PAT)**

1. Go to `https://dev.azure.com/your-org/_usersSettings/tokens`
2. Click "New Token"
3. Scopes needed:
   - ✅ Work Items (Read & Write)
   - ✅ Code (Read & Write)
   - ✅ Build (Read & Execute)
   - ✅ Release (Read & Write)
4. Copy the token

**Step 2: Configure in .codestudio/mcp/config.json**

```json
{
  "mcpServers": {
    "azure-devops": {
      "command": "npx",
      "args": ["-y", "@microsoft/azure-devops-mcp"],
      "env": {
        "AZURE_DEVOPS_ORG": "mycompany",
        "AZURE_DEVOPS_PROJECT": "MyProject",
        "AZURE_DEVOPS_PAT": "${process.env.AZURE_DEVOPS_PAT}"
      }
    }
  }
}
```

**Step 3: Test in Code Studio**

Ask Plan Agent:

```
Read work item #1247 from Azure DevOps and create an implementation plan
```

Expected response: Agent reads the work item and generates a plan.

### Example: Plan Agent Reading Work Item

**Agent prompt:**

```
Read work item #1247 from Azure DevOps using mcp_ado_wit_get_work_item.
Create a detailed implementation plan based on the acceptance criteria.
```

**Behind the scenes:**

1. Agent calls: `mcp_ado_wit_get_work_item(project="MyProject", id=1247)`
2. Azure DevOps API returns:
   ```json
   {
     "id": 1247,
     "title": "Add user profile picture upload",
     "state": "Active",
     "assignedTo": "john@company.com",
     "description": "Users should upload profile pictures...",
     "acceptanceCriteria": [
       "Upload works on mobile",
       "Image optimized < 500KB",
       "Stored on S3"
     ]
   }
   ```
3. Plan Agent uses this data to create a detailed plan

---

## Gitea MCP Server: Repository & PR Management

The **Gitea MCP Server** enables agents to:
- Create and manage branches
- Create pull requests
- Add reviewers
- Merge PRs
- Manage issues and comments
- Create releases
- Access file content
- Trigger workflows

### Supported Tools by Category

#### Repositories & Branches

| Tool | Purpose |
|------|---------|
| `create_repo` | Create a new repository |
| `list_my_repos` | List user's repositories |
| `create_branch` | Create a new branch |
| `delete_branch` | Delete a branch |
| `list_branches` | List all branches |

#### Pull Requests

| Tool | Purpose |
|------|---------|
| `create_pull_request` | Create a new PR |
| `list_repo_pull_requests` | List PRs |
| `get_pull_request_by_index` | Get PR details |
| `get_pull_request_diff` | Get PR diff/changes |
| `merge_pull_request` | Merge PR |
| `create_pull_request_reviewer` | Add reviewers |
| `delete_pull_request_reviewer` | Remove reviewers |

#### Reviews & Comments

| Tool | Purpose |
|------|---------|
| `list_pull_request_reviews` | List reviews on PR |
| `create_pull_request_review` | Create a review |
| `submit_pull_request_review` | Submit pending review |
| `dismiss_pull_request_review` | Dismiss review |
| `create_pull_request_comment` | Add inline comment |

#### Issues

| Tool | Purpose |
|------|---------|
| `create_issue` | Create a new issue |
| `list_repo_issues` | List issues |
| `get_issue_by_index` | Get issue details |
| `create_issue_comment` | Add comment to issue |
| `edit_issue` | Edit issue |

#### Files & Content

| Tool | Purpose |
|------|---------|
| `get_file_content` | Read file content |
| `get_dir_content` | List directory contents |
| `create_file` | Create new file |
| `update_file` | Edit existing file |
| `delete_file` | Delete file |

#### Releases & Tags

| Tool | Purpose |
|------|---------|
| `create_release` | Create a release |
| `list_releases` | List releases |
| `delete_release` | Delete release |
| `create_tag` | Create git tag |
| `list_tags` | List tags |

#### Actions & Workflows

| Tool | Purpose |
|------|---------|
| `list_repo_action_workflows` | List CI/CD workflows |
| `dispatch_repo_action_workflow` | Trigger workflow |
| `get_repo_action_run` | Get workflow run status |
| `list_repo_action_jobs` | List workflow jobs |

### Configuring Gitea MCP

**Step 1: Get Personal Access Token**

1. Go to Gitea Settings → Applications → Personal Access Tokens
2. Create new token with scopes:
   - ✅ repo (full repo access)
   - ✅ user (user info access)
   - ✅ admin (optional, for repo creation)
3. Copy the token

**Step 2: Configure in .codestudio/mcp/config.json**

```json
{
  "mcpServers": {
    "gitea": {
      "command": "gitea-mcp",
      "args": ["-t", "stdio"],
      "env": {
        "GITEA_ACCESS_TOKEN": "${process.env.GITEA_ACCESS_TOKEN}",
        "GITEA_HOST": "https://git.mycompany.com"
      }
    }
  }
}
```

**Step 3: Install gitea-mcp Binary**

```bash
# Using Go (recommended)
go install gitea.com/gitea/gitea-mcp@latest

# Or download from releases
wget https://gitea.com/gitea/gitea-mcp/releases/download/v0.9.0/gitea-mcp-linux-amd64
chmod +x gitea-mcp-linux-amd64
sudo mv gitea-mcp-linux-amd64 /usr/local/bin/gitea-mcp
```

**Step 4: Test in Code Studio**

Ask Coder Agent:

```
Create a new branch for feature/user-profiles in the myapp repository
```

Expected response: Agent creates the branch in Gitea.

### Example: Coder Agent Creating PR in Gitea

**Agent prompt:**

```
I've implemented the feature on branch feature/user-profiles.
Create a pull request in Gitea with:
- Title: "feat(profile): add user picture upload"
- Description: [from implementation plan]
- Target branch: main
- Add john and sarah as reviewers
```

**Behind the scenes:**

1. Agent calls: `create_pull_request(sourceRefName="feature/user-profiles", targetRefName="main", title="feat(profile): add user picture upload")`
2. Gitea API creates PR and returns:
   ```json
   {
     "id": 42,
     "number": 142,
     "title": "feat(profile): add user picture upload",
     "state": "open",
     "url": "https://git.mycompany.com/myapp/pulls/142"
   }
   ```
3. Agent calls: `create_pull_request_reviewer(pullRequestId=142, reviewerIds=[john_id, sarah_id])`
4. Reviewers added

---

## End-to-End Workflow: Work Item to Merge

Now let's see how everything connects. A complete automated workflow:

```
Step 1: Work Item in Azure DevOps
  ├─ ID: 1247
  ├─ Title: "Add user profile picture upload"
  ├─ Acceptance Criteria: [list]
  └─ Assigned to: Developer

Step 2: Plan Agent (reads via Azure DevOps MCP)
  ├─ Tool: mcp_ado_wit_get_work_item(id=1247)
  ├─ Reads: description, acceptance criteria, sprint
  └─ Output: structured implementation plan

Step 3: User approves plan → handoff to Coder

Step 4: Coder Agent (creates branch in Gitea via MCP)
  ├─ Tool: create_branch(branchName="feature/user-profiles")
  ├─ Creates: new branch from main
  └─ Commits: code + tests locally

Step 5: Coder pushes to Gitea
  ├─ Commits include: feat: add user picture upload
  └─ Push: feature/user-profiles branch

Step 6: Coder → handoff to Test Agent

Step 7: Test Agent (validates coverage)
  ├─ Runs: full test suite
  ├─ Coverage: 92% (target: 80% ✅)
  └─ All tests passing ✅

Step 8: Test → handoff to Review Agent

Step 9: Review Agent (validates quality)
  ├─ Checks: security, performance, architecture
  └─ Result: PASS ✅

Step 10: Review → handoff to PR Agent

Step 11: PR Agent (creates PR in Gitea via MCP)
  ├─ Tool: create_pull_request(source="feature/user-profiles", target="main")
  ├─ Adds: detailed description, links to work item
  ├─ Tool: create_pull_request_reviewer(reviewerIds=[...])
  ├─ Tool: create_pull_request_comment(content="Ready for review")
  └─ PR created: https://git.mycompany.com/myapp/pulls/142

Step 12: CI/CD triggered automatically
  ├─ Tool: mcp_ado_pipelines_run_pipeline(pipelineId=5)
  ├─ Builds: passes
  ├─ Tests: all passing
  └─ Coverage: 92%

Step 13: PR Agent (merges PR in Gitea)
  ├─ Tool: merge_pull_request(prId=142, mergeStrategy="squash")
  ├─ PR merged: feature/user-profiles → main
  └─ Branch deleted

Step 14: Agent (links commit to Azure DevOps work item)
  ├─ Tool: mcp_ado_wit_add_artifact_link(
  │   workItemId=1247,
  │   commitId=abc123def456,
  │   linkType="commit"
  │ )
  └─ Commit linked to work item

Step 15: Agent (updates work item status)
  ├─ Tool: mcp_ado_wit_update_work_item(
  │   id=1247,
  │   state="Resolved"
  │ )
  └─ Work item status: Done ✅

Step 16: Agent (send Slack notification)
  ├─ Tool: slack/send_message(
  │   channel="#releases",
  │   text="✅ Feature #1247 merged and deployed!"
  │ )
  └─ Team notified ✅
```

**Total time: ~15 minutes. Zero manual handoffs. Full automation.**

---

## Slack MCP Server: Status Notifications

The **Slack MCP Server** enables agents to:
- Send messages to channels
- Create threads
- Add reactions
- Update messages
- Upload files

### Configuration

```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@ai-town/slack-mcp"],
      "env": {
        "SLACK_BOT_TOKEN": "${process.env.SLACK_BOT_TOKEN}",
        "SLACK_WORKSPACE": "mycompany"
      }
    }
  }
}
```

### Example: Agents Sending Notifications

**In Review Agent:**

```typescript
// Review Agent finishing
await slack.send_message({
  channel: "#dev-releases",
  text: "✅ Code review passed for #1247\n\n" +
        "🔒 Security: PASS\n" +
        "⚡ Performance: PASS\n" +
        "🏛️ Architecture: PASS\n\n" +
        "Ready to merge!"
})
```

**In PR Agent:**

```typescript
// PR created
await slack.send_message({
  channel: "#dev-releases",
  text: "🔀 Pull Request Created\n\n" +
        "PR #142: feat(profile): add user picture upload\n" +
        "Branch: feature/user-profiles → main\n" +
        "Reviewers: @john, @sarah\n" +
        "CI Status: ⏳ In Progress"
})

// Later, when merged
await slack.send_message({
  channel: "#dev-releases",
  text: "✅ PR #142 Merged!\n\n" +
        "Commit: abc123\n" +
        "Linked to: Work Item #1247\n" +
        "Deploying to staging..."
})
```

---

## Security: Managing Tokens & Permissions

### Token Lifecycle

```
1. Create Token (in Azure DevOps / Gitea)
   ↓
2. Store in Environment Variable (not git)
   ↓
3. Inject at Runtime (when Code Studio starts)
   ↓
4. Agent uses token (MCP server validates)
   ↓
5. Token expires / revoked (security refresh)
```

### Best Practices

| Practice | Why | How |
|----------|-----|-----|
| **Never hardcode tokens** | Prevents accidental commits to git | Use `process.env.TOKEN` |
| **Use scoped tokens** | Limits damage if token leaks | "repo:read", not "full access" |
| **Rotate tokens regularly** | Reduces exposure window | Create new token every 90 days |
| **Separate per environment** | Dev token can't access prod | Different tokens for dev/staging/prod |
| **Audit token usage** | Track when agents use external APIs | Enable API logging |

### Example: Secure Configuration

**File: .codestudio/mcp/config.json**

```json
{
  "mcpServers": {
    "azure-devops": {
      "env": {
        "AZURE_DEVOPS_ORG": "mycompany",
        "AZURE_DEVOPS_PAT": "${AZURE_DEVOPS_PAT}"
      }
    },
    "gitea": {
      "env": {
        "GITEA_HOST": "https://git.mycompany.com",
        "GITEA_ACCESS_TOKEN": "${GITEA_TOKEN}"
      }
    }
  }
}
```

**File: .env (git ignored)**

```bash
export AZURE_DEVOPS_PAT="pat_xxxxx_xxxxx_xxxxx"
export GITEA_TOKEN="token_xxxxx_xxxxx_xxxxx"
```

**File: .gitignore**

```
.env
.env.local
.env.*.local
```

**On startup:**

```bash
source .env  # Load tokens
code  # Launch with tokens available
```

---

## Automation Workflows: Real-World Examples

### Workflow 1: Auto-Respond to New Work Items

**Trigger:** New work item created in Azure DevOps

**Automation:**

```
1. Notification: New work item #1300 created
2. Plan Agent triggered automatically
3. Plan Agent calls: mcp_ado_wit_get_work_item(id=1300)
4. Reads: title, description, acceptance criteria
5. Generates: implementation plan
6. Updates work item: Adds comment with plan
   Tool: mcp_ado_wit_add_work_item_comment(
     workItemId=1300,
     comment="📋 Plan generated by Code Studio:\n[plan details]"
   )
7. Notifies team: slack/send_message(channel="#dev", text="Plan ready for review")
```

### Workflow 2: Sprint Planning Automation

**Trigger:** Sprint starts

**Automation:**

```
1. Agent queries: mcp_ado_work_list_team_iterations(team="MyTeam")
2. Gets: current sprint ID
3. Queries: mcp_ado_wit_get_work_items_for_iteration(iterationId=123)
4. Gets: all work items for sprint
5. For each work item:
   - Checks: assigned? estimated? have acceptance criteria?
   - Updates: missing fields or adds comments
6. Generates sprint report:
   - Total: 12 items
   - Estimated: 45 story points
   - Team capacity: 40 points
   - Slack notification: "⚠️ Sprint overbooked by 5 points"
```

### Workflow 3: Release Automation

**Trigger:** All work items for release marked "Done"

**Automation:**

```
1. Query Azure DevOps: All "Resolved" items for v1.5.0
2. For each item, use Gitea MCP to find linked commits
3. Generate release notes:
   - Features completed
   - Bugs fixed
   - Performance improvements
4. Create release in Gitea:
   Tool: create_release(
     tagName="v1.5.0",
     name="Release 1.5.0",
     body="[generated release notes]"
   )
5. Update Azure DevOps:
   Tool: mcp_ado_wit_add_artifact_link(
     workItemId=1300,
     releaseId="v1.5.0",
     linkType="release"
   )
6. Notify team: Slack message with release summary
```

---

## Troubleshooting MCP Connection Issues

### Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| **"Connection refused"** | MCP server not running | Check if binary is installed, restart Code Studio |
| **"Invalid token"** | Token expired or wrong | Regenerate token, verify in config |
| **"Permission denied"** | Token lacks scopes | Regenerate with proper scopes (repo:write, work_item:write) |
| **"Timeout"** | API server unreachable | Check network, verify URL in config |
| **"Unknown tool"** | Tool name incorrect | Check tool names in official docs |
| **"Rate limited"** | Too many API calls | Implement backoff, reduce request frequency |

### Debug Checklist

```
□ Token is valid (not expired)
□ Token has correct scopes
□ Config file is valid JSON
□ Environment variables are set: source .env
□ MCP binary is in PATH: which gitea-mcp
□ Network connectivity: ping gitea.com / dev.azure.com
□ Check logs: ~/.gitea-mcp/gitea-mcp.log
□ Try manual API call: curl -H "Authorization: Bearer $TOKEN" https://...
```

---

## Validation Checklist: Is Your MCP Setup Working?

### Azure DevOps MCP

- [ ] Configured in `.codestudio/mcp/config.json`
- [ ] Personal Access Token valid and has scopes: work items, code, build
- [ ] Test: Agent reads a work item successfully
- [ ] Test: Agent creates a work item
- [ ] Test: Agent updates work item status
- [ ] Test: Agent links commit to work item

### Gitea MCP

- [ ] Configured in `.codestudio/mcp/config.json`
- [ ] API token valid and has "repo" scope
- [ ] Test: Agent lists branches in repository
- [ ] Test: Agent creates a branch
- [ ] Test: Agent creates a pull request
- [ ] Test: Agent merges a pull request
- [ ] Test: Agent adds reviewer to PR

### End-to-End Workflow

- [ ] Work item → Plan Agent → creates plan ✅
- [ ] Plan → Coder Agent → creates branch in Gitea ✅
- [ ] Coder implements → Test Agent → validates ✅
- [ ] Test passes → Review Agent → checks quality ✅
- [ ] Review passes → PR Agent → creates PR ✅
- [ ] PR created → Agent links to work item ✅
- [ ] PR merges → Agent updates work item status ✅
- [ ] Complete → Slack notification sent ✅

---

## Hands-On Exercise: Full MCP Integration (90 minutes)

### Part 1: Azure DevOps MCP Setup (20 min)

1. Create Personal Access Token in Azure DevOps
2. Add Azure DevOps MCP to `.codestudio/mcp/config.json`
3. Test: Ask Plan Agent to "Read work item #[your-id]"
4. Verify: Agent successfully reads the work item

### Part 2: Gitea MCP Setup (20 min)

1. Create Personal Access Token in Gitea
2. Add Gitea MCP to `.codestudio/mcp/config.json`
3. Install gitea-mcp binary
4. Test: Ask agent to "Create a branch feature/test-mcp"
5. Verify: Branch created in Gitea

### Part 3: Slack MCP Setup (10 min)

1. Create Slack bot token
2. Add Slack MCP to config
3. Test: Send a message to #dev-testing channel
4. Verify: Message appears in Slack

### Part 4: Integration Test (20 min)

1. Create a test work item in Azure DevOps
2. Plan Agent reads work item (via MCP)
3. Coder Agent creates branch in Gitea (via MCP)
4. Make code changes, commit
5. Coder Agent creates PR in Gitea (via MCP)
6. Agent links commit to work item (via MCP)

### Part 5: Full Workflow (20 min)

1. Create a simple feature work item in Azure DevOps
2. Run entire pipeline through all agents
3. Verify: Work item → Plan → Code → Test → Review → PR → Merge → Status Update
4. Check: All MCP calls succeeded, no manual intervention needed

---

## Lesson Summary

!!! success "Key Takeaways from Lesson 5"
    1. **MCP is the bridge** between agents and external services (Azure DevOps, Gitea, Slack).
    2. **Azure DevOps MCP** enables work item management, PR creation, and build triggering.
    3. **Gitea MCP** enables repository management, branch creation, and PR workflows.
    4. **Configuration** is centralized in `.codestudio/mcp/config.json` with environment variables for secrets.
    5. **Security first**: Never hardcode tokens, use scoped tokens, rotate regularly.
    6. **End-to-end automation** flows from work item creation to deployment with zero manual handoffs.
    7. **Slack integration** keeps teams informed automatically.
    8. **Troubleshooting** is straightforward with proper logging and debugging.
    9. **Complete workflow** spans planning, coding, testing, review, and release.
    10. **Full automation** reduces errors, improves traceability, and frees humans to focus on judgment and exceptions.

---

## Next Steps

- **Lesson 6** focuses on **AI-Readable Documentation** — How agents generate and maintain up-to-date architecture docs, API references, and decision records
- Before moving on, ensure all MCP servers are working and agents can successfully read from and write to external systems

---

<div class="next-lesson">
  <a href="../lesson-04-agent-ecosystem/">← Lesson 4: Building Your Agent Ecosystem</a>
  <a href="../lesson-06-ai-readable-docs/">Lesson 6: AI-Readable Documentation →</a>
</div>
