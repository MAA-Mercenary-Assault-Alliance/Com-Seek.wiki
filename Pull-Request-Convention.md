# 📄 Wiki Page

# Pull Request Template

## General Guidelines

* Use the provided pull request template in every submission.
* Keep the title clear and descriptive (e.g., `feature: add user authentication`).
* Link the pull request to related issues using `Closes #<issue-number>` or `Fixes #<issue-number>`.
* Keep pull requests small and focused—avoid mixing unrelated changes.

## Description

* Provide a short summary of the changes introduced.
* Clearly explain the purpose of the pull request and what problem it solves.
* Include relevant screenshots or logs for UI or visual changes.
* Note any side effects or breaking changes.

## Checklist

* [ ] Code follows the [[Style Guide]].
* [ ] Branch follows the [[Branch Naming Convention]].
* [ ] All new features include documentation updates.
* [ ] Unit tests are added/updated for new or changed code.
* [ ] CI/CD pipeline passes without errors.

## Review Requirements

* At least 1 other member must review and approve the pull request.
* Reviewer should confirm:

  * Code readability and maintainability.
  * No hard-coded credentials or secrets.
  * Tests and documentation are sufficient.
* Feedback should be constructive and aimed at improvement.

## Workflow Integration

* Pull request must merge into the **development branch**, never directly into **main**.
* PR should be linked to the sprint board or milestone in GitHub Project.
* DONE means: all checklist items are completed, issues are linked, and the pull request is approved.

---

# 📂 `PULL_REQUEST_TEMPLATE.md`

```markdown
# Pull Request

## Description
Please include a clear and concise summary of the changes.  
- What feature/fix is being added?  
- Why is this needed?  
- Screenshots or logs if applicable.  

Closes # (issue)

---

## Type of Change
- [ ] 🚀 New feature
- [ ] 🐛 Bug fix
- [ ] 📝 Documentation update
- [ ] 🔧 Refactor
- [ ] ✅ Test update
- [ ] ⚡ Performance improvement

---

## Checklist
- [ ] Code follows the [Style Guide](../wiki/Style-Guide).
- [ ] Branch follows the [Branch Naming Convention](../wiki/Branch-Naming-Convention).
- [ ] Documentation updated if needed.
- [ ] Tests added or updated.
- [ ] CI/CD pipeline passes.

---

## Reviewer Notes
- Any particular area to focus on?  
- Potential risks or edge cases reviewers should test?  

---

## Workflow
- Target branch: `development`  
- Linked issue(s): #  
- Milestone/Sprint:  
```

---

# 📝 Example Pull Request

**Title:** `feature: add user login system`

**Body:**

```markdown
# Pull Request

## Description
This PR adds a **user login system** with JWT-based authentication.  
- Implements login endpoint `/auth/login`  
- Validates credentials against database  
- Returns signed JWT token on success  

Closes #12

---

## Type of Change
- [x] 🚀 New feature
- [ ] 🐛 Bug fix
- [ ] 📝 Documentation update
- [ ] 🔧 Refactor
- [ ] ✅ Test update
- [ ] ⚡ Performance improvement

---

## Checklist
- [x] Code follows the [Style Guide](../wiki/Style-Guide).
- [x] Branch follows the [Branch Naming Convention](../wiki/Branch-Naming-Convention).
- [x] Documentation updated with usage examples.
- [x] Unit tests added for login endpoint.
- [x] CI/CD pipeline passes with no errors.

---

## Reviewer Notes
- Pay special attention to JWT expiration (set to 1 hour).  
- Confirm that password hashing via bcrypt is secure.  
- Validate that failed login attempts return the correct error messages.  

---

## Workflow
- Target branch: `development`  
- Linked issue(s): #12  
- Milestone/Sprint: Sprint 3  
```
