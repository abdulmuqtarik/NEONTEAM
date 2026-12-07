# NEON TEAM Governance

**Status:** Founding governance proposal, effective upon adoption by the community's founding leadership.

This document defines how NEON TEAM is coordinated, how technical authority is delegated and how decisions are reviewed. It is intended to evolve through transparent, recorded amendments.

## 1. Governance principles

1. Open participation with accountable stewardship.
2. Authority is scoped to a role, project and demonstrated responsibility.
3. Technical decisions should be evidence-based and documented.
4. Contributors retain their rights in their contributions, subject to the selected project license.
5. Safety, privacy, legality and safeguarding requirements cannot be waived for convenience.
6. Leadership must enable succession, not create permanent single-person dependencies.

## 2. Governance bodies and roles

### Community Director / Chief Engineer

Provides founding direction, coordinates the engineering programme, maintains community-wide standards and resolves cross-project technical disputes. The role does not confer ownership of contributors' work.

### Senior Engineering Council

A group of appointed senior engineers and experienced maintainers. It reviews cross-project architecture, security-sensitive changes, engineering standards and technical disputes. Until the council is formed, the Chief Engineer coordinates these reviews and records decisions.

### Project Maintainers

Each active project has a named maintainer responsible for its roadmap, issue triage, technical quality, reviews, releases and handover documentation. Maintainers may delegate review authority but remain accountable for the project.

### Senior Engineers

Provide design review, mentoring, technical guidance and approval for changes within their delegated scope. Senior status is earned through demonstrated competence, judgment, reliability and constructive collaboration.

### Junior Developers

Implement scoped tasks, write tests, improve documentation, participate in reviews and ask for design guidance. Juniors may own a feature or project after a maintainer explicitly delegates that responsibility.

### Beginner and Kid Teams

Participate in age-appropriate learning tracks and supervised projects. They do not receive production credentials, privileged repository roles or unsupervised access to sensitive systems. A designated mentor supervises work involving minors.

### Community Contributors

May propose issues, submit pull requests, documentation, research, designs and feedback. Public contributors do not need membership or write permission to contribute.

## 3. Progression and appointment

Progression is based on evidence, not age, popularity, tenure alone or academic credentials.

- **Beginner:** completes orientation and makes guided contributions.
- **Junior developer:** demonstrates reliable scoped implementation, testing, documentation and review responsiveness.
- **Senior engineer:** demonstrates sustained technical judgment, design ability, security awareness, mentoring and responsible delivery.
- **Project maintainer:** is explicitly appointed for a defined project and scope, with documented responsibilities and a succession plan.

A promotion or appointment should cite contribution history, review quality, project outcomes and conduct. No one is entitled to a privileged role solely by requesting it.

## 4. Decision-making

### Project-level decisions

The project maintainer leads ordinary decisions and consults affected contributors. Significant architectural changes require a written proposal or decision record.

### Cross-project decisions

The Senior Engineering Council reviews changes affecting shared infrastructure, common standards, security boundaries or multiple projects.

### Community-wide decisions

Changes to mission, governance, membership principles or community-wide rules require public notice and an opportunity for member feedback. The founding leadership records the decision and its rationale.

### Deadlocks and urgent action

Seek consensus first. If unresolved, the responsible decision-maker may decide within their delegated scope and must record the alternatives and rationale. Urgent action to contain a security or safeguarding risk may be taken immediately, followed by a documented review.

## 5. Repository authority

- `main` is the stable branch and is protected by repository rules.
- Contributors work in forks or authorized feature branches.
- Pull requests are the normal route into protected branches.
- No one approves their own pull request.
- Maintainers may merge only within their assigned scope.
- Repository administrators manage access, settings and recovery; administrative access is not a substitute for technical review.
- Changes to access control, secrets, release signing or security workflows require a second authorized reviewer wherever technically possible.

## 6. Conflict of interest

A reviewer or decision-maker must disclose a material conflict, including a direct financial interest or personal involvement that could reasonably affect impartial review. Another maintainer should handle the decision where practical.

## 7. Conduct, complaints and appeals

Concerns may be raised privately with a designated community steward or through the repository's documented reporting channel. Reports should be handled confidentially, fairly and with protection against retaliation. The person handling a complaint should not investigate a complaint about themselves.

Actions may include coaching, a warning, removal from a project role, temporary restriction or community removal, depending on severity and applicable policy. Serious safety, harassment, exploitation or security concerns require prompt escalation.

Appeals should be reviewed by a person or group not responsible for the original decision, where available.

## 8. Review and succession

Governance should be reviewed at least every six months during the founding period and annually thereafter. Role holders should document operational knowledge and identify a deputy or successor for critical responsibilities.

## 9. Amendments

Proposed amendments must be discussed publicly, include a rationale and impact assessment, and be recorded with an effective date. Emergency amendments must be reviewed after the immediate risk has passed.

## 10. Founding status

This is a proposed initial model. The repository owner and founding leadership must formally adopt it, appoint role holders and configure the corresponding GitHub permissions before it is treated as fully operational.
