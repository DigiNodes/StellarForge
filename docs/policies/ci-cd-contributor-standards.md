# StellarForge CI/CD and Contributor Standards

**Status:** Approved  
**Policy owner:** Project Maintainers  
**Implementation owners:** Component Maintainers  
**Applies to:** Official StellarForge repositories and project-controlled modules

## 1. Purpose

This policy defines shared expectations for contributor changes, automated validation, workflow security, review, and release controls across StellarForge.

It establishes common quality and security outcomes without requiring every repository to use the same language, package manager, CI provider, workflow layout, or status-check names. Each repository must implement controls appropriate to its technology, scope, maturity, and risk.

This policy supplements the project governance and security policies. It does not replace repository-specific contribution instructions, architecture decisions, or release procedures.

## 2. Authority and repository ownership

The StellarForge governance repository defines shared project expectations. Each component repository owns its implementation, tests, CI workflows, credentials, release pipeline, and contributor backlog.

- **Project Maintainers** define and approve project-wide security, release, and governance expectations and resolve cross-repository ownership questions.
- **Component Maintainers** translate shared expectations into repository-specific checks, review rules, release procedures, and contributor documentation.
- **Contributors** follow both this policy and the applicable component repository's contribution guidance. Contribution does not grant administrative, release, signing, deployment, or production authority.

A shared policy must not imply that planned repositories are active or impose implementation work on a repository that has not been approved. Repository scope and lifecycle remain governed by [REPOSITORIES.md](../../REPOSITORIES.md).

## 3. Pull request quality

Pull requests should be focused, reviewable, and explicit about their effect.

Contributors should:

- describe the problem, intended change, and relevant context;
- identify user-visible, API, configuration, data, or compatibility effects;
- link related issues or decisions when they exist;
- document migration or rollout requirements when applicable;
- include tests and documentation appropriate to the change;
- disclose known limitations and follow-up work rather than presenting incomplete work as complete.

Changes should not combine unrelated refactors, generated output, formatting churn, or dependency updates with functional work unless the combination is necessary and explained.

Generated files should be updated only when they are part of the repository's documented build or release process. Secrets, private operational details, and sensitive vulnerability information must not be included in public pull requests.

## 4. Automated quality checks

Each active implementation repository MUST maintain automated validation appropriate to its code and risk. The repository's contribution guide must explain how contributors run the relevant checks locally and identify the checks required before merge.

Depending on the repository, validation may include:

- dependency and lockfile consistency;
- formatting and linting;
- static analysis and type checking;
- compilation, packaging, or build validation;
- unit and integration tests;
- API, schema, or compatibility checks;
- end-to-end, smoke, and cross-platform tests;
- security and dependency analysis.

Repositories may combine checks into jobs or workflows that fit their toolchain. Shared policy does not prescribe universal workflow names or require every check category in every repository.

Required status checks must correspond to real, maintained checks and must be configured consistently with the repository's branch protection or ruleset. Maintainers should periodically verify that required check names still match the checks actually reported by CI.

## 5. Testing and regression prevention

Tests should demonstrate the behavior being changed, including relevant failure paths and boundary conditions.

- Bug fixes SHOULD include a regression test that would fail without the fix.
- New behavior MUST include appropriate success and failure-path coverage.
- Refactors SHOULD preserve existing behavior through relevant tests.
- Security-sensitive changes MUST include validation of the security boundary being changed.
- Platform-specific behavior SHOULD be tested on each supported platform or through a documented representative matrix.

A failing or flaky test must not be disabled, skipped, or weakened solely to obtain a green pipeline. If a test must be quarantined, the pull request should explain the reason, scope, owner, and expected resolution. Repositories should set coverage expectations appropriate to their architecture; this policy does not impose one universal percentage.

## 6. Security and supply-chain controls

Implementation repositories MUST apply security controls appropriate to their threat model. At minimum:

- use least-privilege permissions for CI identities and automation;
- use reproducible dependency installation and commit the appropriate lockfiles;
- pin or otherwise control third-party CI actions and dependencies; use immutable references such as commit SHAs where practical;
- review dependency and build-script changes for unexpected execution or network behavior;
- avoid executing untrusted contributor-controlled code in privileged contexts;
- protect release, signing, publishing, and deployment credentials;
- keep secrets, private keys, seed phrases, tokens, and credentials out of source, logs, artifacts, and public workflow output;
- use explicit network and signing boundaries for network-sensitive operations;
- ensure production or Mainnet behavior is deliberate and cannot become an accidental default.

Security findings that may expose a vulnerability MUST be reported privately through the affected repository's security reporting process, not through a public issue or governance pull request. See [SECURITY.md](../../SECURITY.md).

## 7. Workflow and credential management

Workflow authors and maintainers must consider the trust level of each event that can trigger automation.

- Pull-request validation must not receive production secrets or unnecessary write permissions.
- Workflows triggered by untrusted contributions must not expose privileged tokens to contributor-controlled code.
- Checkout credentials, persisted tokens, artifacts, caches, and reusable workflows must be configured with the minimum access required.
- Write-capable automation should be separated from ordinary validation where practical.
- Release and deployment credentials must be protected through repository or organization controls and restricted environments where supported.
- Short-lived credentials or OIDC-based authentication SHOULD be preferred over long-lived secrets where supported and appropriate.

Any workflow that can publish packages, sign artifacts, deploy services or contracts, or change protected project state must have an explicit owner and an auditable authorization path. Project governance must never require contributors to disclose wallet keys, signing secrets, or production credentials.

## 8. Review and merge requirements

Every implementation repository must document its merge requirements and enforce them through branch protection or rulesets where supported.

As a shared baseline, a pull request SHOULD receive at least one approval from an eligible reviewer other than its author. Repository-specific rules may require additional approvals, Code Owner review, approval of the latest push, resolved review threads, or specialized maintainer review.

Changes affecting shared public interfaces, project-wide security assumptions, release compatibility, repository ownership, or governance require Project Maintainer review and, where appropriate, a project decision record.

Reviewers should assess correctness, tests, compatibility, security, maintainability, and documentation. Approval is not a substitute for required automated checks.

A merge must not bypass required review or validation merely to clear a queue, meet a wave deadline, or accelerate a release. An exceptional bypass, where repository controls permit one, must be explicitly authorized by the appropriate maintainer, narrowly scoped, documented with its rationale and risk, and followed by the missing validation and review as soon as practical.

## 9. Release and publication controls

Repositories own their release and publication procedures, which must be documented and appropriate to the artifact being distributed.

Release, publication, and deployment must be distinguishable from ordinary pull-request validation. Where applicable:

- only authorized maintainers or protected automation may initiate privileged release operations;
- release credentials must be isolated from untrusted pull-request workflows;
- release inputs must be traceable to an identified source revision;
- versioning, changelog, and compatibility expectations must be documented;
- provenance, checksums, signatures, or attestations SHOULD be provided where supported and appropriate;
- deployment targets and network selections must be explicit;
- post-release verification and rollback or recovery expectations must be documented.

A successful build does not by itself establish that an artifact was published, deployed, or verified. Documentation and status reports must distinguish those states.

## 10. CI failure handling

A failed required check blocks merge until the failure is understood and resolved, or an authorized, documented exception is applied under the review requirements above.

Maintainers and contributors should:

1. identify the failing job, step, and affected revision;
2. determine whether the cause is a product defect, test defect, workflow/configuration defect, infrastructure failure, or external dependency;
3. preserve useful logs and reproducible evidence without exposing secrets;
4. fix the underlying cause or document a narrowly scoped temporary mitigation;
5. rerun the affected checks and any relevant dependent validation;
6. update the pull request or issue with the result and remaining limitations.

Repeatedly rerunning a deterministic failure without investigating it is not an acceptable resolution. Temporary mitigations should have an owner and a clear condition for removal.

## 11. Evidence and completion standards

Completion claims must be accurate, specific, and reproducible. Contributors and maintainers should identify:

- the source revision or pull request validated;
- the checks executed and their outcomes;
- relevant test, build, or security evidence;
- any checks not run and why;
- known limitations, risks, or follow-up work.

Distinguish implementation completion, CI validation, review approval, merge, artifact publication, deployment, and post-deployment verification. Do not describe work as released, deployed, production-ready, or stable unless the corresponding evidence supports that claim.

## 12. Repository-specific profiles and exceptions

Each active repository may define a profile that maps these shared expectations to its technology, workflows, supported platforms, and risk. Its contributor documentation should identify required checks, local commands, review requirements, release boundaries, and any repository-specific controls.

A repository-specific profile may add stricter requirements. It must not silently weaken a shared security or governance expectation.

An exception must document:

- the affected repository and requirement;
- the reason the requirement cannot currently be met;
- the scope and duration of the exception;
- compensating controls and residual risk;
- the approving maintainer;
- the review date or condition for expiry.

Exceptions should be narrow and temporary. Material cross-repository exceptions require Project Maintainer approval.

## 13. Adoption and maintenance

Component Maintainers are responsible for reconciling local contributor documentation and CI configuration with this policy. Adoption should reflect the repository's actual capabilities and current state; it must not claim checks, controls, or release processes exist before they are implemented and verified.

Project Maintainers may update this policy through a focused governance pull request. Material changes should explain the rationale and identify affected repositories. Component-specific implementation changes remain in the owning repository.

This policy does not declare any component stable, released, or production-ready.

## 14. Related governance documents

- [Contributing to StellarForge](../../CONTRIBUTING.md)
- [StellarForge Governance](../../GOVERNANCE.md)
- [StellarForge Security Policy](../../SECURITY.md)
- [Repository Map](../../REPOSITORIES.md)
- [Architecture Principles](../architecture/README.md)
- [Project Decision Records](../decisions/README.md)
