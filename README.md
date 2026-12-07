# Test

Enterprise NVDA Screen Reader Accessibility Automation Framework

Act as a Senior Accessibility Automation Architect, SDET and TypeScript expert with expertise in Playwright, NVDA, Guidepup, WCAG 2.2 AA and WAI-ARIA Authoring Practices.

1. Objective

Design an enterprise-grade, scalable, reusable, data-driven NVDA screen reader accessibility automation framework for an e-commerce website using Playwright and TypeScript.

The framework must validate actual NVDA speech output, screen reader navigation, component interactions, dynamic announcements and end-to-end customer journeys.

Do not limit the implementation to DOM attributes, ARIA snapshots or simulated screen reader behaviour. Use real NVDA speech as the primary source of screen reader evidence.

2. Existing project analysis

Before proposing the implementation:

- Analyze the existing Playwright TypeScript project.
- Understand page objects, locators, fixtures, helpers, customer journeys, test data and environment configurations.
- Identify existing accessibility and NVDA-related implementations, if available.
- Identify reusable functionality and architectural limitations.
- Evaluate which existing business flows can be reused without bypassing genuine screen reader interactions.

Design the ideal architecture from first principles. Do not retain an existing implementation merely because it already exists.

Avoid unnecessary changes to the functional automation framework.

3. NVDA test design strategy

Design the test coverage across five independent levels.

Element-level testing

Validate:

- Accessible name.
- Accessible role.
- Accessible value.
- Selected, checked, expanded and collapsed states.
- Required and invalid states.
- Disabled and read-only states.
- Accessible descriptions and instructions.

Component-level testing

Create reusable NVDA accessibility contracts for:

- Buttons and links.
- Text inputs.
- Checkboxes.
- Radio groups.
- Dropdowns.
- Comboboxes.
- Search suggestions.
- Navigation menus.
- Accordions.
- Modal dialogs.
- Drawers.
- Carousels.
- Tabs.
- Sliders.
- Quantity selectors.
- Product cards.
- Product image galleries.
- Tables.
- Forms.
- Live regions.
- Toast messages.
- Error alerts.

Each contract must define applicable screen reader interactions, expected speech information, state transitions and relevant WCAG criteria.

Support different component patterns and native HTML implementations without enforcing unnecessary ARIA attributes.

Page-level testing

Validate:

- Page title and navigation context.
- Heading navigation.
- Landmark navigation.
- Reading order.
- Main content discoverability.
- Meaningful links and controls.
- Product information discoverability.
- Form navigation.
- Skip navigation.
- Appropriate page structure.

State-level testing

Validate dynamic accessibility states such as:

- Search suggestions appearing.
- Search results updating.
- No search results.
- Filters applied or cleared.
- Product variant selected.
- Product availability changed.
- Product added to cart.
- Product removed from cart.
- Quantity updated.
- Price or total updated.
- Invalid promotional code.
- Modal opened or closed.
- Form validation errors.
- Delivery option selected.
- Payment method selected.
- Order confirmation.

Determine the appropriate announcement or navigation feedback based on the actual interaction pattern. Do not assume every state change requires a live region.

Customer journey-level testing

Design real screen reader journeys for:

- Browse category and select product.
- Search and add product to cart.
- Guest checkout.
- Registered customer checkout.
- Account registration.
- Sign-in.
- Product comparison.
- Product variant selection.
- Protection plan selection.
- Promotional code application.
- Checkout error recovery.
- Delivery selection.
- Payment method selection.
- Order tracking.
- Order cancellation.
- Product return.
- Stock notification.

Maintain a continuous browser session throughout each journey.

Do not bypass navigation using direct URLs, programmatic focus, mouse clicks or JavaScript-triggered interactions when the purpose of the test is to validate screen reader task completion.

Restrict payment, order placement and destructive operations to explicitly authorized test environments.

4. NVDA engine architecture

Evaluate Guidepup and its Playwright integration for controlling real NVDA instances.

Verify the supported APIs and compatibility with the installed package versions before generating implementation code.

Design the following independent modules:

- NVDA session manager.
- Guidepup adapter.
- Screen reader navigation engine.
- Browse and focus mode manager.
- Speech capture engine.
- Speech normalization engine.
- Speech expectation resolver.
- Speech matching engine.
- Contextual speech validator.
- Dynamic announcement validator.
- Component contract executor.
- Customer journey executor.
- NVDA health-check service.
- Evidence collector.
- Result normalizer.
- Reporting integration.

Clearly define the responsibility, interfaces, dependencies and execution lifecycle of each module.

Use SOLID principles, dependency injection, Adapter Pattern and Strategy Pattern where appropriate. Avoid unnecessary abstractions.

5. Speech capture strategy

Design a reliable mechanism to capture actual NVDA speech after each user interaction.

The capture mechanism must:

- Isolate speech associated with individual actions.
- Prevent stale speech from contaminating results.
- Handle delayed and asynchronous announcements.
- Capture multiple speech phrases.
- Preserve announcement order.
- Associate speech with the intended component and action.
- Support configurable timeouts.
- Detect interrupted or incomplete announcements where possible.
- Detect NVDA or speech capture failures.
- Preserve raw speech before normalization.
- Avoid unnecessary fixed sleeps.
- Distinguish missing announcements from infrastructure failures.

Use bounded polling and appropriate speech stabilization strategies.

Do not assume that clearing speech history automatically eliminates pending speech from previous actions.

6. Speech validation strategy

Do not use exact sentence matching as the default validation strategy.

Implement deterministic, configurable speech matching strategies supporting:

- Required phrases.
- Optional phrases.
- Forbidden phrases.
- Alternative accepted phrases.
- Regular expressions.
- Ordered sequences.
- Contextual matching.
- Dynamic values.
- Name, role, value and state validation.
- Asynchronous announcements.
- Negative-state validation.

For example, if the expected speech is:

"Black, radio button, checked, 1 of 3"

The framework should validate the required semantic information rather than requiring identical sentence ordering.

However, it must not incorrectly pass:

"Black, radio button, not checked"

Ensure that required phrases belong to the correct control and action rather than combining unrelated announcements to produce a false pass.

Support legitimate differences caused by browser versions, NVDA versions, verbosity settings and interaction modes.

Do not use an LLM as the primary speech assertion engine.

7. Expected speech generation

Define a reliable source of truth for expected speech.

Expected information must be derived from:

- Applicable WCAG success criteria.
- WAI-ARIA Authoring Practices.
- Approved component accessibility requirements.
- Business requirements.
- Independent test data.
- Reviewed screen reader behaviour.

Do not blindly record the current NVDA speech and treat it as correct.

Do not derive expected accessible names exclusively from the same accessibility attributes being tested.

For example, if a product colour selector has an incorrect accessible name, the test must detect the defect rather than accepting that incorrect name as its expected value.

Support dynamic expectations for:

- Product names.
- Product prices.
- Product variants.
- Quantities.
- Search result counts.
- Delivery charges.
- Protection plan details.
- Order totals.
- Form labels.
- Validation messages.

Define a review and approval mechanism for expected speech definitions.

8. Data-driven component contracts

Design reusable contracts with application-specific bindings.

For example, a RadioGroup NVDA contract should be reusable for:

- Product colour selection.
- Product size selection.
- Delivery options.
- Protection plans.
- Payment methods.

The generic contract should contain the validation logic.

The application binding should contain:

- Component identifier.
- Target locator.
- Navigation strategy.
- Expected accessible name.
- Expected role.
- Expected state.
- Expected dynamic values.
- Supported interactions.
- Applicable test cases.
- Preconditions.

Separate reusable contract logic from application-specific selectors and expected values.

Design a strongly typed TypeScript model and validated configuration schema.

9. NVDA navigation strategy

Support real screen reader navigation, including:

- Tab and Shift+Tab.
- Heading navigation.
- Landmark navigation.
- Link navigation.
- Button navigation.
- Form control navigation.
- Sequential reading.
- Arrow-key navigation.
- Enter and Space activation.
- Escape dismissal.
- Browse mode.
- Focus mode.

Use bounded navigation attempts to avoid infinite loops.

Validate that the intended control has actually been reached before interacting with it.

Where appropriate, use browser accessibility information and DOM inspection as supporting evidence, but never substitute them for actual NVDA speech.

10. Master test case catalogue

Generate a comprehensive NVDA test case catalogue for the e-commerce website.

Every test case must contain:

- Unique test case ID.
- Test case title.
- Module.
- Page template.
- Component.
- Application state.
- Customer journey reference.
- Testing level.
- Component contract reference.
- Preconditions.
- Test data.
- Screen reader navigation steps.
- User interaction.
- Expected speech information.
- Required phrases or semantic expectations.
- Accepted alternatives.
- Forbidden phrases.
- Expected application behaviour.
- Applicable WCAG criteria.
- Priority.
- Automation feasibility.
- Execution environment.
- Evidence requirements.
- Manual review requirements.

Classify test cases as:

- Fully automatable.
- Partially automatable.
- Manual assessment required.
- Not applicable with justification.

Avoid redundant test cases while preserving coverage for distinct component implementations and business-critical states.

Generate the catalogue in a human-readable Markdown format and a machine-readable TypeScript or JSON format.

Maintain a single source of truth to prevent catalogue duplication.

11. WCAG traceability

Map NVDA test cases to applicable WCAG 2.2 Level A and AA criteria, including where relevant:

- 1.1.1 Non-text Content.
- 1.3.1 Info and Relationships.
- 1.3.2 Meaningful Sequence.
- 2.1.1 Keyboard.
- 2.1.2 No Keyboard Trap.
- 2.4.1 Bypass Blocks.
- 2.4.2 Page Titled.
- 2.4.3 Focus Order.
- 2.4.4 Link Purpose.
- 2.4.6 Headings and Labels.
- 2.5.3 Label in Name.
- 3.3.1 Error Identification.
- 3.3.2 Labels or Instructions.
- 3.3.3 Error Suggestion.
- 3.3.8 Accessible Authentication.
- 4.1.2 Name, Role, Value.
- 4.1.3 Status Messages.

Do not claim complete WCAG conformance based on NVDA automation results.

Distinguish normative WCAG requirements from recommended ARIA interaction patterns and application-specific usability expectations.

12. Execution infrastructure

Design an independent Playwright NVDA execution project.

Evaluate:

- Windows interactive desktop execution.
- Headed browser execution.
- Guidepup and NVDA installation.
- Browser and NVDA version compatibility.
- Exclusive desktop session access.
- One worker per interactive desktop session.
- NVDA language and verbosity configuration.
- Screen reader startup and shutdown.
- Browser focus management.
- Environment safety guards.
- Test data isolation.
- Session recovery.
- Execution timeouts.
- GitLab CI/CD integration.

Do not assume that an ordinary headless Linux runner can execute real NVDA tests.

Design execution profiles for:

- NVDA smoke testing.
- Component regression.
- Page and state regression.
- Customer journey regression.
- Release validation.
- On-demand component testing.

13. Reporting and evidence

Design a unified result model containing:

- Run ID.
- Test case ID.
- Page and component.
- Interaction and navigation mode.
- Expected speech.
- Actual raw speech.
- Normalized speech.
- Missing information.
- Unexpected information.
- Speech matching results.
- Expected application state.
- Actual application state.
- WCAG references.
- Customer impact.
- Severity.
- Screenshot where applicable.
- Focus information.
- Supporting accessibility structure.
- Browser and NVDA versions.
- Execution duration.
- Remediation guidance.

Support the following result statuses:

- Passed.
- Failed.
- Blocked.
- Needs review.
- Not executed.
- Not applicable.

Distinguish confirmed accessibility defects from test infrastructure failures and uncertain speech interpretation.

Integrate NVDA results with the overall accessibility reporting architecture.

Support HTML, JSON and Excel reports, defect deduplication, baseline comparison and regression tracking.

Protect sensitive customer information in speech transcripts and execution artifacts.

14. Framework self-testing

Design controlled accessibility fixture pages containing known accessible and inaccessible implementations.

Use these fixtures to validate the NVDA engine itself.

Include scenarios such as:

- Correct accessible name.
- Missing accessible name.
- Incorrect role.
- Incorrect selected state.
- Missing error announcement.
- Correct live region announcement.
- Delayed announcement.
- Multiple unrelated announcements.
- Stale speech contamination.
- Incorrect focus restoration.
- Incorrect browse or focus mode.
- NVDA unavailable.
- Speech capture timeout.

Verify that the framework correctly detects known defects and does not generate false passes.

Unit test the speech normalizer, matcher, expectation resolver, configuration validator and result processor.

15. Required deliverables

Before implementation, produce:

1. Existing project assessment.
2. High-level architecture diagram.
3. Low-level architecture diagram.
4. Module responsibility matrix.
5. Recommended folder structure.
6. TypeScript interfaces and data models.
7. NVDA execution lifecycle diagram.
8. Speech capture and validation sequence diagram.
9. Component contract design.
10. Application binding design.
11. Master NVDA test case catalogue.
12. WCAG traceability matrix.
13. Customer journey coverage matrix.
14. Windows execution infrastructure design.
15. GitLab CI/CD execution strategy.
16. Reporting and evidence architecture.
17. Performance and scalability strategy.
18. Flakiness prevention strategy.
19. Framework self-testing strategy.
20. Implementation roadmap with dependencies and acceptance criteria.

Create Kiro specification documents:

- requirements.md
- design.md
- tasks.md

16. Implementation rules

- Use real NVDA speech output.
- Keep the framework deterministic.
- Keep test scripts thin.
- Centralize reusable validation logic.
- Avoid hardcoded selectors in generic contracts.
- Avoid exact speech matching unless explicitly justified.
- Do not bypass genuine screen reader interactions.
- Avoid arbitrary fixed waits.
- Do not introduce unnecessary services or dependencies.
- Keep NVDA execution independent from other accessibility validation engines.
- Ensure failures are reproducible and supported by evidence.
- Clearly distinguish verified application behaviour from assumptions.
- Do not fabricate expected speech or unsupported Guidepup APIs.

17. Implementation sequence

First, analyze the project and produce the complete architecture and specification documents.

Then propose a minimal proof of concept covering:

1. Button name and role announcement.
2. Radio group name and selected state.
3. Modal dialog announcement and focus management.
4. Form validation error announcement.
5. Dynamic add-to-cart announcement.

Use the proof of concept to establish speech capture reliability, matching accuracy, execution timing and infrastructure compatibility.

Do not generate hundreds of NVDA test scripts before validating the core engine.

Do not modify existing source files or begin full implementation until I review and approve the architecture, test design and implementation plan.

accessibility/
├── engines/
│   └── nvda/
│       ├── nvda.engine.ts
│       ├── nvda.adapter.ts
│       ├── speech-capture.ts
│       ├── speech-normalizer.ts
│       ├── speech-matcher.ts
│       ├── speech-validator.ts
│       ├── navigation.ts
│       ├── session-manager.ts
│       └── health-check.ts
│
├── contracts/
│   └── nvda/
│       ├── button.contract.ts
│       ├── dialog.contract.ts
│       ├── radio-group.contract.ts
│       ├── checkbox.contract.ts
│       ├── combobox.contract.ts
│       ├── form.contract.ts
│       ├── landmark.contract.ts
│       └── live-region.contract.ts
│
├── expectations/
│   └── nvda/
│       ├── global.json
│       ├── homepage.json
│       ├── product-listing.json
│       ├── product-details.json
│       ├── cart.json
│       └── checkout.json
│
├── tests/
│   └── nvda/
│       ├── components/
│       ├── pages/
│       ├── states/
│       └── journeys/
│
└── playwright.nvda.config.ts


Finalize the NVDA architecture using a Hybrid Deterministic Speech Validation Engine.

Do not use exact speech matching as the sole validation strategy. Do not introduce AI, LLM APIs or machine learning dependencies.

Build the design around the following validation strategies:

1. Rule-based validation for accessible names, roles, values and states.
2. Pattern-based validation using regular expressions, required phrases, accepted alternatives and forbidden phrases.
3. Numerical validation for product prices, quantities, durations, delivery charges and cart totals.
4. Contextual validation to associate speech with the correct component, action and application state.
5. Sequence validation for screen reader navigation, structural information and customer journeys.
6. Independent business-state assertions to validate actual application behaviour.

Use real NVDA through Guidepup for speech capture.

Implement a centralized expectation resolver that combines reusable component contracts, reviewed static business information and independent dynamic test data.

Design a simple custom NVDA assertion API so test scripts remain thin and reusable.

The engine must distinguish confirmed failures, ambiguous speech, missing expectations and infrastructure failures.

Do not pass a test solely because speech approximately matches an expected sentence. Prevent false passes caused by negative states, stale speech, incorrect numerical values and unrelated announcements.

Use reviewed speech snapshots only as supporting regression evidence.

Keep the architecture modular without unnecessary abstractions. Ensure all validation works locally without external APIs.

Design framework self-tests using known accessible and inaccessible fixtures to measure false positives, false negatives and execution reliability.

Update requirements.md, design.md and tasks.md accordingly.

Do not implement application test cases until I approve the finalized architecture.
<img width="932" height="850" alt="clipboard-79f1c13d-465f-4458-a83b-69e859db0e94" src="https://github.com/user-attachments/assets/df45a36e-5856-405d-9084-4f954e6d5a41" />

