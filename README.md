# Bug Tracking System

## How to Use This Bug Tracking System

### For AI Assistants and Developers

This bug tracking system follows a specific lifecycle for managing issues:

#### 1. **Creating New Issues**
- Add bugs to the appropriate category file (e.g., `ui-ux-bugs.md`, `error-handling-bugs.md`)
- Use the following template:
```markdown
## [Number]. [Brief Bug Title]
**Status**: 🔴 Active Bug / 🟡 Needs Investigation / 🔵 Feature Request
**Severity**: Critical / High / Medium / Low
**Location**: [Specific file/component/page where issue occurs]

### Description
[Clear description of the issue]

### Expected
[What should happen]

### Actual
[What actually happens]

### Error (if applicable)
```
[Error message or stack trace]
```

### Steps to Reproduce (if applicable)
1. [Step one]
2. [Step two]
```

#### 2. **Investigation Process**
- Change status from 🔴 to 🟡 when investigating
- Add findings under an "Investigation Notes" section
- Document root causes, affected files, and potential solutions
- Update severity based on findings
- **Consider consolidation**: If multiple issues share the same root cause or scope, suggest combining them into a single, more comprehensive issue

#### 3. **Resolution Process**
- When fixing a bug, implement the solution in the codebase
- Test thoroughly to ensure the fix works, suggest user tests when external/manual input is needed
- Document what was changed and why

#### 4. **Cleanup After Resolution**
- **DO NOT** change status to 🟢 (Fixed) or add resolution notes
- **REMOVE** the entire bug entry from the file
- Update the counts in ISSUE-TRACKER.md file
- Keep the file structure even if a file becomes empty (serves as template)

#### 5. **File Organization**
- `ISSUE-TRACKER.md` - Project-specific list of active issues and counts
- `functional-bugs.md` - Features not working as expected
- `ui-ux-bugs.md` - User interface and experience problems
- `performance-bugs.md` - Speed, optimization, and resource usage issues
- `security-bugs.md` - Vulnerabilities, authentication, and authorization issues
- `integration-bugs.md` - API, third-party services, and external system issues
- `feature-requests.md` - New features or enhancements (not bugs)

### Important Notes
- This system maintains only **active** issues
- Resolved issues are removed to keep the tracking clean
- Empty files are kept as templates for future issues
- Always update the total counts after adding or removing issues


## Bug Status Legend
- 🔴 Active Bug - Confirmed and needs fixing
- 🟡 Needs Investigation - Requires more information
- 🟢 Fixed - Resolved but kept for reference (Note: Fixed bugs are removed from tracking)
- 🔵 Feature Request - Enhancement or new feature


## Example Workflow

### Creating a Bug
```markdown
## 1. User Login Fails After Session Timeout
**Status**: 🔴 Active Bug
**Severity**: High
**Location**: auth/SessionManager.js

### Description
Users cannot log back in after their session expires

### Expected
Should redirect to login page and allow re-authentication

### Actual
Shows blank screen with console error
```

### After Investigation
```markdown
## 1. User Login Fails After Session Timeout
**Status**: 🟡 Needs Investigation
**Severity**: High
**Location**: auth/SessionManager.js

### Description
Users cannot log back in after their session expires

### Investigation Notes
- Session token not being cleared from localStorage
- Auth middleware tries to use expired token
- Need to implement proper token refresh logic

### Root Cause
Missing cleanup of expired authentication tokens

### Consolidation Note
This issue could be combined with "Password Reset Fails" (Issue #3) as both stem from the same authentication token management problem.
```

### After Resolution
- Bug is fixed in the codebase
- **Remove the entire entry** from the bug file
- Update the count in ISSUE-TRACKER.md (Active Bugs: 5 → 4)
- File may become empty - that's okay, keep it as a template
