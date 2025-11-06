---
description: Initialize a new specification with detailed project description and requirements
allowed-tools: Bash, Read, Write, Glob
argument-hint: <issue-number> <project-description>
---

# Spec Initialization

Initialize a new specification based on the provided issue number and project description:

**Issue Number**: $1
**Project Description**: $2 $3 $4 $5 $6 $7 $8 $9 ${10} ${11} ${12} ${13} ${14} ${15}

## Task: Initialize Specification Structure

**SCOPE**: This command initializes the directory structure, metadata, and git branch based on the issue number and project description provided.

### 1. Validate Issue Number
- Check that $1 is a valid number
- If $1 is not provided or invalid, stop with error: "Issue number is required as first argument. Usage: /kiro:spec-init <issue-number> <project-description>"

### 2. Generate Feature Name
Create a concise, descriptive feature name from the project description ($2 onwards).
**Check existing `.kiro/specs/` directory to ensure the generated feature name is unique. If a conflict exists, append a number suffix (e.g., feature-name-2).**

### 3. Create Git Branch
Create and checkout a new git branch using the pattern: `feature/issue-$1-[generated-feature-name]`

**Branch Creation Process**:
- Verify git repository exists (check `.git/` directory)
- Check if branch already exists: `git rev-parse --verify feature/issue-$1-[generated-feature-name]`
- If branch exists, stop with error: "Branch feature/issue-$1-[generated-feature-name] already exists. Please use a different issue number or delete the existing branch."
- Create and checkout new branch: `git checkout -b feature/issue-$1-[generated-feature-name]`
- Confirm branch creation: `git branch --show-current`

**Note**: The "issue-" prefix enables GitHub's automatic issue-branch linking feature.

**Note**: If not in a git repository, skip branch creation and show warning: "Not a git repository. Skipping branch creation."

### 4. Create Spec Directory
Create `.kiro/specs/[generated-feature-name]/` directory with:
- `spec.json` - Metadata and approval tracking
- `requirements.md` - Lightweight template with project description

**Note**: design.md and tasks.md will be created by their respective commands during the development process.

### 5. Initialize spec.json Metadata
Create initial metadata with approval tracking and issue number:
```json
{
  "feature_name": "[generated-feature-name]",
  "issue_number": $1,
  "branch_name": "feature/issue-$1-[generated-feature-name]",
  "created_at": "current_timestamp",
  "updated_at": "current_timestamp",
  "language": "ja",
  "phase": "initialized",
  "approvals": {
    "requirements": {
      "generated": false,
      "approved": false
    },
    "design": {
      "generated": false,
      "approved": false
    },
    "tasks": {
      "generated": false,
      "approved": false
    }
  },
  "ready_for_implementation": false
}
```

### 6. Create Requirements Template
Create requirements.md with project description:
```markdown
# Requirements Document

## Project Description (Input)
$2 $3 $4 $5 $6 $7 $8 $9 ${10} ${11} ${12} ${13} ${14} ${15}

## Requirements
<!-- Will be generated in /kiro:spec-requirements phase -->
```

### 7. Update CLAUDE.md Reference
Add the new spec to the active specifications list with the generated feature name and a brief description.

## Next Steps After Initialization

Follow the strict spec-driven development workflow:
1. **`/kiro:spec-requirements <feature-name>`** - Create and generate requirements.md
2. **`/kiro:spec-design <feature-name>`** - Create and generate design.md (requires approved requirements)
3. **`/kiro:spec-tasks <feature-name>`** - Create and generate tasks.md (requires approved design)

**Important**: Each phase creates its respective file and requires approval before proceeding to the next phase.

## Output Format

After initialization, provide:
1. Issue number ($1) and generated feature name with rationale
2. Created git branch name: `feature/issue-$1-[generated-feature-name]`
3. Brief project summary
4. Created spec.json path
5. **Clear next step**: `/kiro:spec-requirements <feature-name>`
6. Explanation that spec directory and git branch were created, following stage-by-stage development principles

**Note**: The branch name includes "issue-" prefix for GitHub's automatic issue-branch linking.