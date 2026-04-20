# Sprint 1 Plan

## Sprint Details

| Field | Info |
|-------|------|
| Sprint | Sprint 1 |
| Duration | 2 weeks |
| Start Date | TBD |
| End Date | TBD |
| Total Story Points | 18 |

---

## Sprint Goal

Deliver a working authentication flow and core dashboard so that users can register, log in, and view their main interface by the end of Sprint 1.

---

## Selected Stories

| ID | User Story | Priority | Story Points |
|----|------------|----------|--------------|
| US-01 | As a user, I want to register an account so that I can access the platform. | High | 3 |
| US-02 | As a user, I want to log in with my email and password so that I can securely access my data. | High | 2 |
| US-03 | As a user, I want to reset my password via email so that I can recover my account. | High | 3 |
| US-04 | As a user, I want to view a dashboard so that I can see a summary of my activity. | High | 5 |
| US-05 | As a user, I want to create a new item/entry so that I can add data to the system. | High | 5 |

---

## Sprint Backlog Tasks

### US-01 — Register an account
- [ ] Design registration form UI
- [ ] Implement form validation (frontend)
- [ ] Build registration API endpoint
- [ ] Connect frontend to API
- [ ] Write unit tests

### US-02 — Log in
- [ ] Design login form UI
- [ ] Implement authentication logic
- [ ] Set up session/token management
- [ ] Handle error states (invalid credentials)

### US-03 — Password reset
- [ ] Build forgot password UI
- [ ] Implement email sending service
- [ ] Create reset token generation and expiry logic
- [ ] Build reset password form

### US-04 — Dashboard
- [ ] Design dashboard layout
- [ ] Implement summary stats component
- [ ] Implement empty state UI
- [ ] Connect dashboard to API data

### US-05 — Create item
- [ ] Design create item form
- [ ] Implement form validation
- [ ] Build create item API endpoint
- [ ] Write confirmation/success feedback

---

## Definition of Done

- Code is reviewed and merged to the main branch
- All acceptance criteria are met
- Unit tests written and passing
- No critical bugs open
- Feature is deployed to the staging environment
