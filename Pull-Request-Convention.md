# 📂 `PULL_REQUEST_TEMPLATE.md`

```markdown
# Pull Request

## What's New
- Briefly describe the change (feature, fix, improvement, etc.)
- Mention any screenshots/logs if UI related.

---

## Acceptance Criteria
- [ ] Meets the requirements or solves the linked issue.
- [ ] Tests updated/added if needed.
- [ ] Documentation updated if needed.
- [ ] CI/CD pipeline passes.

---

## Type of Change
- [ ] 🚀 New feature
- [ ] 🐛 Bug fix
- [ ] 📝 Documentation update
- [ ] 🔧 Refactor
- [ ] ✅ Test update
- [ ] ⚡ Performance improvement

---

## Reviewer Notes
- Anything specific reviewers should focus on?  
- Potential risks or edge cases to test?
```

---

# 📝 Example Pull Request (simplified)

**Title:** `feature: add user login system`

**Body:**

```markdown
# Pull Request

## What's New
- Added JWT-based user login system.
- Endpoint: `/auth/login`.
- Returns signed JWT token on successful login.

---

## Acceptance Criteria
- [x] Login validates user credentials.
- [x] JWT expiration set to 1 hour.
- [x] Unit tests included for valid/invalid login attempts.
- [x] CI/CD passes with no errors.

---

## Type of Change
- [x] 🚀 New feature
- [ ] 🐛 Bug fix
- [ ] 📝 Documentation update
- [ ] 🔧 Refactor
- [ ] ✅ Test update
- [ ] ⚡ Performance improvement

---

## Reviewer Notes
- Check bcrypt password hashing implementation.
- Ensure proper error responses on failed login attempts.
```