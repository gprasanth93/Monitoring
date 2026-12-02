
# ARK Database Studio — Complete Functional, UX and Technical Implementation Handoff

**Project:** ARK Portal  
**Feature:** Database Studio  
**Implementation target:** Existing ARK Portal React/Mantine frontend and Node.js backend  
**Audience:** Claude 5.5 / Implementation engineer  
**Status:** Approved product direction; backend integrations and resource policies require codebase verification

---

# 1. Objective

Implement **ARK Database Studio**, a modern, guided PostgreSQL database creation and configuration experience within the existing ARK Portal.

Database Studio should make database provisioning and configuration accessible to developers who have little or no PostgreSQL infrastructure knowledge, while giving experienced engineers precise control over resources and database parameters.

The central design principle is:

**Users should focus on what they want their database to do, not on how PgMaker represents its configuration internally.**

For example, a developer should be able to select a region, choose a database size, accept recommended PostgreSQL settings, and initiate a release without understanding CPU classes, memory mappings, I/O burst configurations, or PostgreSQL configuration files.

An experienced engineer should be able to select exact CPU, memory, storage, I/O, and PostgreSQL parameters, with appropriate validation and explanations.

The interface should provide both experiences without making the basic path unnecessarily complicated.

Database Studio will support three principal workflows:

1. Creating a new PGaaS PostgreSQL database.
2. Generating a PGaaS configuration JSON object for an app.hsbc application.
3. Updating the configuration of an existing PGaaS database.

The first and third workflows result in approved release operations. The app.hsbc workflow generates JSON only.

Database Studio must integrate into the actual existing ARK application. Do not create an unrelated standalone application or copy the demonstration HTML.

# 2. Mandatory Codebase Discovery

Before making implementation changes, inspect the actual repository and identify existing functionality that can be reused.

Inspect:

- ARK Portal's React, TypeScript, Mantine, and shared design-system structure.
- Current routing, navigation, authentication, and authorization mechanisms.
- Existing database profile pages and database inventory services.
- PgMaker configuration APIs and actual configuration schemas.
- Existing PostgreSQL version and VM class mappings.
- Implementation-group ownership and user membership information.
- Existing Git integration and repository identification mechanisms.
- Current release management integration, if any.
- ServiceNow approval mechanisms.
- Host Profile APIs and available region/environment server metadata.
- Backend API conventions, error handling, and state management.
- Existing theme tokens and reusable UI components.

Do not invent backend contracts when equivalent functionality already exists.

Where necessary integrations do not yet exist, define small, typed interfaces that can be implemented later. Keep unimplemented operations clearly identified.

Database Studio should be developed in a modular manner, without introducing a new microservice unless an actual technical constraint justifies it.

# 3. Product Design and Experience

## 3.1 Overall design philosophy

The user experience should feel similar to a polished Apple product configurator adapted for an enterprise infrastructure platform.

This means:

- One major decision per screen.
- Large, clear headings.
- Concise explanations.
- Compact, elegant option cards.
- Generous but controlled whitespace.
- Strong visual hierarchy.
- Minimal visual clutter.
- Smooth screen transitions.
- Consistent interaction patterns.
- Clear feedback following every selection.
- Advanced controls available when needed.
- No unnecessary technical configuration exposed to beginners.

Avoid traditional enterprise forms with dozens of inputs visible simultaneously.

The experience should feel like a guided product journey rather than a configuration management console.

However, **do not hide useful information merely to make the UI simpler**.

Every decision should help users understand what they are choosing, why it matters, and when another option might be more appropriate.

## 3.2 Visual styling

Reuse ARK's existing design system and Mantine components.

The approved visual direction is:

- Professional dark and light themes.
- Subtle glassmorphism.
- Semi-transparent surfaces.
- Restrained background blur.
- Thin borders.
- Soft shadows.
- Controlled blue accents.
- Smooth selection transitions.
- Minimal decorative elements.
- No excessive gradients or animated distractions.

The selected tile should be visibly distinguishable without relying solely on color.

Use glass effects primarily on cards, navigation surfaces, and secondary panels.

Avoid overusing blur or transparency where it compromises contrast or readability.

## 3.3 Layout and scrolling

The main wizard should occupy the available application viewport.

At common enterprise desktop resolutions, including approximately 1366×768 and 1440×900, aim to display the primary decision and navigation without scrolling the entire page.

Recommended layout:

- Compact ARK navigation/header.
- Step title and a short explanation.
- Main selection area occupying most of the available space.
- Optional contextual help within the selection area.
- Compact progress indicator.
- Persistent Back and Continue controls.
- Advanced settings shown in a dedicated panel or dialog when appropriate.

Avoid making tiles unnecessarily large.

If a screen contains extensive information, such as the full PostgreSQL parameter catalog, use an internally scrollable or paginated content area while keeping the main wizard navigation accessible.

Do not sacrifice accessibility or readability simply to eliminate all scrolling.

## 3.4 User interaction

Use clear selection states and contextual guidance.

Where possible, selections should update immediately without requiring an additional Save button.

For example:

- Choosing a region immediately highlights the region.
- Choosing a VM size displays its effective resources.
- Selecting a PostgreSQL version updates the available parameters.
- Editing a resource updates related validation.
- A settings dialog validates before accepting a change.

The Continue button should only be enabled when the current step has sufficient valid information.

Avoid unnecessary confirmation dialogs for reversible choices.

Provide Save Draft and Exit functionality for workflows requiring several decisions.

---

# 4. Database Studio Entry Point

Add a Database Studio entry to the ARK navigation.

The landing page should present two primary actions.

## Create New

Allows users to create a PostgreSQL database or generate an app.hsbc configuration.

## Modify Existing

Allows users to find an existing database and change its resources or PostgreSQL configuration.

These actions should be presented as two elegant, concise cards.

Do not make them oversized.

Use a short title, brief description, and recognizable icon.

The landing page should not expose JSON configuration or complex PostgreSQL terminology.

---

# 5. New Database Creation — Overall Flow

The creation journey should follow this sequence:

1. Choose destination platform.
2. Choose PGaaS or app.hsbc.
3. Choose region and relevant environment.
4. Identify the application/database and ownership.
5. Choose VM resources.
6. Choose PostgreSQL version.
7. Configure optional PostgreSQL parameters and libraries.
8. Review selections.
9. Complete the appropriate final action.

For PGaaS, the final action is creating a release.

For app.hsbc, the final action is generating configuration JSON.

The wizard should adapt its inputs and completion behavior based on the selected path.

The two paths should reuse the same core UI components and configuration logic wherever possible.

---

# 6. Step One — Destination Platform

The first question should be straightforward:

**Where would you like to create your database?**

Currently, the only supported destination is:

**IVM Platform**

Do not display unsupported future destinations such as Google Cloud or Alibaba Cloud as selectable options.

The architecture may support additional providers later, but those options should not clutter the current experience.

After selecting IVM, proceed to the deployment type.

# 7. Step Two — PGaaS or app.hsbc

Present two clear options.

## Option A — PGaaS

Description:

Create and manage a PostgreSQL database directly through the enterprise PGaaS platform.

Selecting this option initiates a workflow that eventually produces an approved release package and provisions a database through the existing PgMaker/platform mechanisms.

## Option B — app.hsbc

Description:

Generate a PostgreSQL configuration for an application using app.hsbc.

Selecting this option does **not** directly provision a database.

The configuration is intended to be copied into the application's existing configuration, where the downstream app.hsbc automation initiates database creation.

These paths have different outputs and must remain clearly separated.

The user should understand the distinction before proceeding.

---

# 8. Step Three — Region and Environment

Ask:

**Where should your database live?**

Display the supported IVM regions:

- UK — United Kingdom.
- HK — Hong Kong.
- US — United States.
- CN — China.

## Region tiles

Each region should be represented by a compact glassmorphism card containing:

- Country or regional flag.
- Short region code.
- Readable region name.
- Current server counts for UAT and Production.

The UAT and Production counts should appear in small, unobtrusive text toward the bottom-left of each card.

Example presentation:

**United Kingdom — UK**  
UAT: 18 servers · PROD: 86 servers

The numbers above are examples only and must not be hardcoded as actual platform statistics.

## Host Profile integration

Retrieve server counts from Host Profile through the existing ARK backend.

Prefer a single aggregated API request returning counts across all regions and environments rather than individual API requests for each card.

Server counts should be derived using a consistent definition of eligible hosts and environment labels.

A server count is informational only. It must not imply sufficient spare capacity to place a new VM.

If metrics are unavailable, display an unobtrusive unavailable state rather than blocking the entire wizard.

## Environment selection

Where the actual provisioning contract requires an environment, explicitly ask the user to choose UAT or Production.

Do not silently infer the target environment from the displayed server counts.

Use region/environment restrictions supplied by the backend to prevent selection of unsupported combinations.

---

# 9. Step Four — Database Identity and Ownership

This step is different for PGaaS and app.hsbc.

## 9.1 PGaaS database name

PGaaS users must be able to enter the name of the new database.

Database names must be **globally unique across all regions and environments**.

The availability check must cover:

- Existing provisioned databases.
- Databases currently being created.
- Pending approved or unapproved creation releases.
- Reserved names awaiting deployment.

As users type, perform a debounced backend availability check.

Possible states:

- Checking availability.
- Name available.
- Name already taken.
- Invalid naming format.
- Unable to verify availability.

Use concise messages next to the input.

Do not say a name is available based only on a client-side list.

Naming rules should come from the actual PgMaker/platform conventions, including permitted characters, lengths, normalization, and case sensitivity.

When a release is created, the platform should securely reserve the chosen name.

The reservation mechanism must prevent two concurrent requests from successfully claiming the same name.

The Reconciler or authoritative provisioning service must validate uniqueness again during deployment.

A frontend validation result must never be the final uniqueness guarantee.

## 9.2 Existing Git repository

For PGaaS, repositories are created separately.

**ARK must use an existing repository and must not automatically create a new database Git repository.**

Allow users to select or enter the existing repository using whichever reliable lookup mechanism already exists in ARK.

Validate that:

- The repository exists.
- It is the correct repository type.
- The user has the required authorization.
- The repository is compatible with the intended configuration.
- The selected target configuration location is valid.

The eventual configuration change will be written to that repository during the approved release workflow.

## 9.3 Implementation group

Implementation groups represent database ownership.

Users belonging to the owning implementation group should be able to perform authorized operations on the database.

Populate available groups using the existing identity/ownership source.

Prefer presenting groups relevant to the signed-in user rather than a large unrestricted list.

The backend must enforce membership and action permissions.

Do not rely on a frontend ownership filter as a security boundary.

Any privileged administrative override must be explicitly authorized and audited.

## 9.4 app.hsbc application identity

For app.hsbc, capture the existing application repository identity, including the `git_repo_id` required by the configuration contract.

Do not create a repository.

Validate the repository identifier and the associated application/ownership information using existing systems where available.

The final output is still JSON only.

ARK must not automatically commit the generated configuration into the application repository.

---

# 10. Step Five — VM Resource Selection

This is one of the most important screens in Database Studio.

Users should be able to choose resources at three levels of complexity:

1. Standard T-shirt size.
2. Custom resource classes.
3. Exact resource values.

The default experience should show standard sizes.

Experienced users can deliberately switch to more granular controls.

## 10.1 T-shirt sizes

Create five standard profiles:

- S
- M
- L
- XL
- XXL

These should provide meaningful resource allocations with understandable descriptions.

### Proposed initial sizing matrix

| Profile | CPU | Memory | Disk |
|---|---|---|---|
| S | 2 vCPU | 4 GB | 100 GB |
| M | 4 vCPU | 8 GB | 250 GB |
| L | 8 vCPU | 16 GB | 500 GB |
| XL | 12 vCPU | 32 GB | 1 TB |
| XXL | 16 vCPU | 64 GB | 2 TB |

**These are proposed starting values, not confirmed PgMaker production standards.**

Before enabling them for real provisioning, verify the supported resource ranges, storage allocation policies, I/O tiers, KVM constraints, and existing class mappings.

Each standard profile also needs an approved I/O configuration.

Do not invent production I/O throughput or burst limits.

## 10.2 Presentation of T-shirt sizes

Each size should have a compact selection card showing:

- Profile name.
- CPU allocation.
- Memory allocation.
- Disk allocation.
- I/O tier or throughput information where available.
- A brief explanation of typical suitability.

Avoid vague claims such as guaranteeing a profile can handle a particular number of queries or users.

Workload suitability should be expressed as guidance rather than performance promises.

Show the effective resources in human-readable units.

If a user chooses a standard size, the system should automatically populate its associated resource values.

## 10.3 Custom resource classes

Provide a second configuration mode:

**Customize resources**

Users can independently select CPU, memory, storage, and I/O classes.

For example:

- CPU: C0
- Memory: M1
- Storage: S2
- I/O: I2

A user should be able to begin with the standard S profile and customize just one component.

Changing CPU should not automatically reset storage or memory choices unless a validated platform dependency requires it.

Each class selection should explain the actual resources it represents.

The mappings must come from a centrally maintained catalog derived from the existing platform configuration.

## 10.4 Exact numeric configuration

For PGaaS, provide an expert configuration mode:

**Specify exact resources**

Users should be able to enter raw resource allocations such as:

- CPU: 6 cores.
- Memory: 6 GB.
- Storage: 1 TB.
- I/O: custom throughput/burst allocation.

PgMaker currently accepts raw resource values, so the PGaaS output should contain actual numeric/backend-compatible values.

The interface should not expose encoded I/O strings unless absolutely necessary.

For example, the backend may expect a value similar to `15728640_31457280_1000`.

Determine the exact interpretation and units of each component by inspecting existing PgMaker code.

Then provide appropriately labelled numeric inputs with units and explanations.

The generated output must preserve the exact format expected by the backend.

## 10.5 VM validation

All inputs require validation.

Validate:

- Numeric type.
- Positive values where required.
- Integer constraints for CPU counts.
- Supported memory allocations.
- Storage limits and increments.
- I/O limits and burst ranges.
- Region/environment-specific restrictions.
- Relationships between selected resources.
- Platform resource policies.

Provide immediate inline feedback.

Do not allow an invalid resource configuration to reach the final release stage.

## 10.6 Administrative approvals

Some custom resource values may require administrator approval.

Design the validation and policy model so approval requirements can be attached to unusual or exceptional resource selections.

Initially, display warnings or informational messages based on currently available policies.

Do not pretend that automatic administrative approval routing is already implemented if it is still a future capability.

The release workflow should eventually collect these additional approvals on the same release page.

## 10.7 PGaaS versus app.hsbc output

This difference is mandatory:

**PGaaS:** Resolve T-shirt sizes and resource classes to actual raw resource values.

**app.hsbc:** Generate the defined resource class codes required by the application's configuration contract.

Do not accidentally serialize PGaaS raw values into the app.hsbc class-based configuration.

If the existing app.hsbc schema does not support arbitrary numeric resources, do not offer its unsupported exact-value mode.

The UI can reuse resource selection components, but the supported choices and final serialization must differ.

---

# 11. Step Six — PostgreSQL Version Selection

Ask:

**Which PostgreSQL version would you like to use?**

The default should be the latest internally approved PostgreSQL version supported by PGaaS.

Do not automatically select the latest publicly released PostgreSQL major version unless it is approved by the platform.

Display version choices in a clear, compact list or set of cards.

For each version, display:

- PostgreSQL major version.
- Whether the version is recommended.
- Support status.
- Any relevant platform compatibility notice.

Only approved versions should be available for new database creation.

The initial supported-version list can be stored in a controlled, versioned configuration catalog.

Later, it may be populated from a platform API.

Changing PostgreSQL version must trigger revalidation of:

- Selected PostgreSQL parameters.
- Approved shared libraries.
- Version-dependent parameter names.
- Parameter ranges and defaults.
- Unsupported settings.

If an existing selection is no longer valid, explain why and ask the user to resolve it.

Do not silently discard custom settings.

---

# 12. Step Seven — PostgreSQL Configuration

This screen must support beginners and advanced PostgreSQL users equally well.

## 12.1 Default behavior

The recommended default should be:

**Use managed PostgreSQL defaults**

When this is selected, do not generate arbitrary parameter overrides.

The output should normally contain an empty `pg_config` object unless the actual backend contract requires otherwise.

The PostgreSQL installation should continue using the platform-managed configuration baseline.

Do not confuse PostgreSQL's upstream defaults with the PGaaS-managed configuration baseline.

Explain that the database will use settings managed by the platform.

Developers who do not understand PostgreSQL configuration should be able to continue without changing anything.

## 12.2 Customization entry point

Provide a secondary action:

**Customize PostgreSQL settings**

This opens a well-structured configuration explorer.

Do not immediately show hundreds of parameters.

Start with popular and useful configuration categories.

Suggested categories:

- Memory and caching.
- Connections and sessions.
- Query planning and performance.
- Parallel processing.
- WAL and checkpoints.
- Replication.
- Autovacuum and maintenance.
- Logging and diagnostics.
- Timeouts.
- Security and authentication.
- Storage and I/O.
- Advanced settings.

The categorization should ultimately follow PostgreSQL metadata and internal platform conventions.

## 12.3 Popular settings

Highlight frequently adjusted settings such as:

- `max_connections`
- `shared_buffers`
- `work_mem`
- `maintenance_work_mem`
- `effective_cache_size`
- `statement_timeout`
- `idle_in_transaction_session_timeout`
- `max_parallel_workers`
- `max_parallel_workers_per_gather`
- `max_worker_processes`
- `autovacuum_max_workers` or its version-appropriate equivalent
- `checkpoint_timeout`
- `max_wal_size`
- `random_page_cost`
- `effective_io_concurrency`
- `log_min_duration_statement`

This is a discovery list, not a requirement to expose each setting without restrictions.

Verify each parameter against the selected PostgreSQL version and internal policy.

## 12.4 Full PostgreSQL parameter catalog

The Advanced Settings experience must support the **complete discoverable PostgreSQL configuration parameter catalog for each supported PostgreSQL major version**.

Do not stop at a hand-maintained list of 100–150 parameters.

Use PostgreSQL's authoritative parameter metadata.

A practical approach is to collect and version metadata from the `pg_settings` view on approved PostgreSQL builds.

Useful metadata includes:

- Parameter name.
- Description.
- Category.
- Data type.
- Unit.
- Minimum value.
- Maximum value.
- Allowed enum values.
- Built-in default.
- Active/platform baseline where available.
- Configuration context.
- Restart or reload implications.
- PostgreSQL version.
- Source or parameter origin.

Build or import a versioned metadata catalog so the frontend can retrieve parameter definitions for the chosen PostgreSQL version.

Extension-defined parameters may require the corresponding extension or module to be installed or loaded before their metadata is discoverable. Account for that when generating the catalog.

Display all relevant discoverable settings, but distinguish:

- Editable and approved settings.
- Restricted settings.
- Read-only/internal settings.
- Settings requiring special administrative approval.
- Settings unavailable in the selected version.

**Complete discoverability does not mean unrestricted modification.**

Some settings are unsuitable for self-service modification and should remain read-only or require elevated authorization.

## 12.5 Search experience

Provide a prominent search field.

Users should be able to search by:

- Exact parameter name.
- Partial parameter name.
- Description.
- Category.
- Common related terminology.

Search results should show the parameter name and a concise explanation.

The full catalog must not require a single giant scrolling page.

Use pagination, virtualization, or an internally scrollable results panel.

Keep the main wizard navigation accessible.

## 12.6 Parameter editing experience

Selecting a parameter should open a dedicated, clearly laid-out editor or dialog.

The editor should contain:

1. Parameter name.
2. Plain-language description.
3. What the parameter controls.
4. Why someone might change it.
5. PostgreSQL default.
6. Platform-managed value, where known.
7. Current user override, if any.
8. Valid range or allowed values.
9. Whether a restart or reload is needed.
10. Appropriate input control.
11. Validation feedback.
12. Save and Cancel actions.

Avoid vague descriptions.

For example, `shared_buffers` should explain that it controls PostgreSQL's shared buffer cache and that setting it too high can reduce memory available for other operations.

For complex settings, use brief explanatory text with optional expanded details.

The user should not need to leave the wizard to understand common parameters.

## 12.7 Type-aware input controls

Use the actual PostgreSQL parameter type to select the appropriate UI control.

Examples:

**Boolean:** A switch with Enabled and Disabled states.

**Integer:** Numeric input supporting only permitted integers.

**Real:** Decimal input with correct precision and range handling.

**Enum:** Dropdown containing only allowed values.

**Memory:** Numeric input with appropriate units such as MB or GB.

**Time:** Numeric input with supported duration units.

**String:** Text input with parameter-specific validation.

**Lists:** A structured input when the parameter represents a list and the actual PostgreSQL syntax is understood.

Do not implement all PostgreSQL settings using generic text fields.

Convert display units into the canonical backend representation.

Validate conversions carefully, including supported unit names and integer rounding behavior.

## 12.8 Validation requirements

Validation must occur in the frontend for usability and again on the backend for enforcement.

Validate:

- Supported parameter name.
- PostgreSQL version compatibility.
- Parameter data type.
- Allowed enum values.
- Numeric minimum and maximum.
- Supported units.
- String or list format.
- Platform authorization policy.
- VM resource constraints.
- Cross-parameter dependencies.
- Shared library compatibility.
- Whether a change is permitted through the supported deployment mechanism.

Invalid values must produce actionable error messages.

Do not permit invalid configurations to be packaged.

The frontend must never be considered the authoritative validation layer.

---

# 13. PostgreSQL Settings Must Respect VM Resources

The selected VM configuration and PostgreSQL settings cannot be treated independently.

Database Studio must understand the resources already selected and use them when validating PostgreSQL settings.

For example, a developer should not be allowed to request a 4 GB shared buffer allocation on a 4 GB VM when that violates the platform's memory policy.

## 13.1 VM-aware configuration model

The validation engine must have access to:

- Selected VM CPU allocation.
- Selected VM memory allocation.
- Selected VM storage allocation.
- Selected VM I/O allocation.
- PostgreSQL version.
- Platform reserve/overhead assumptions.
- All explicitly selected PostgreSQL overrides.
- Applicable internal resource and risk policies.

Whenever a resource or PostgreSQL setting changes, dependent constraints should be reevaluated.

## 13.2 Hard limits versus recommendations

Do not treat every PostgreSQL tuning recommendation as an absolute PostgreSQL limit.

There are three categories of findings:

**Hard validation error:** The value is invalid according to PostgreSQL's parameter definition or an enforced platform policy.

**Platform policy violation:** The value is technically accepted by PostgreSQL but prohibited by the enterprise deployment policy.

**Performance warning:** The value is permitted but could be inefficient or dangerous for the selected workload or VM resources.

These must be distinguishable in the UI.

The recommended approach is to prevent proceeding on hard errors, while allowing informational warnings and policy-approved exceptions to follow the appropriate approval process.

## 13.3 Memory-aware validation

Pay particular attention to parameters such as:

- `shared_buffers`
- `work_mem`
- `maintenance_work_mem`
- `autovacuum_work_mem`
- `temp_buffers`
- `effective_cache_size`

Examples of checks:

- A memory setting must not exceed a validated platform limit.
- Shared memory allocations must leave appropriate headroom.
- Memory planning must account for concurrent sessions, parallelism, background workers, and maintenance operations.
- `effective_cache_size` should be explained as a planner estimate rather than an allocation of memory.
- Multiple memory parameters must be evaluated together where appropriate.

Do not assume that `work_mem` is allocated only once per database connection.

Do not calculate total PostgreSQL memory usage by simply summing every configured memory parameter once.

Use defensible estimates and platform-specific rules.

The proposed 40% of VM memory ceiling for `shared_buffers` is a candidate enterprise policy, not a universal PostgreSQL validity limit. Confirm it before enforcing it.

## 13.4 CPU and parallelism

Evaluate worker-related parameters against the selected CPU allocation.

Explain the risks of allocating excessive parallel workers on a small VM.

Use supported configuration relationships and platform policies rather than blindly enforcing every worker parameter to be less than the number of vCPUs.

## 13.5 Storage and WAL

Evaluate applicable storage-sensitive settings against disk allocation.

Consider WAL growth, maintenance space, logging, and checkpoint behavior.

Some storage settings are not fixed reservations, so warnings should reflect their actual semantics.

Do not falsely promise that a specific parameter value guarantees storage will remain within the allocated disk capacity.

## 13.6 I/O-aware settings

Use selected I/O resources to provide meaningful guidance for relevant PostgreSQL I/O settings.

Do not equate PostgreSQL planner-cost parameters directly with physical bandwidth or IOPS limits.

Only implement strict I/O constraints when a validated mapping or policy exists.

## 13.7 Changing VM resources after PostgreSQL tuning

Suppose a user selects 32 GB memory, configures PostgreSQL, then returns to the VM step and reduces memory to 8 GB.

ARK must immediately reevaluate all PostgreSQL overrides.

If some values now violate the new configuration:

- Clearly identify the affected parameters.
- Explain why they are no longer valid.
- Preserve the user's previous values long enough for review.
- Offer appropriate recommended replacements or reset options.
- Prevent final release creation until blocking errors are resolved.

Do not silently reset advanced settings without telling the user.

---

# 14. Shared Library Configuration

PGaaS supports only a controlled set of shared libraries.

Display a searchable selection of approved libraries.

Do not allow users to enter arbitrary library names.

Each option should provide:

- Library name.
- Description.
- Supported PostgreSQL versions.
- Any required restart.
- Dependencies or conflicts where applicable.
- Whether the library is already part of the platform baseline.

Distinguish library preload configuration from creating a PostgreSQL extension inside a database. These are not necessarily the same operation.

Validate compatibility using the selected PostgreSQL version and the actual deployed platform image.

If a library requires special approval, reflect that in the release review.

The generated JSON should include only valid library selections in the structure expected by PgMaker or app.hsbc.

---

# 15. Review Experience

The final review screen is extremely important.

It should look like a readable product summary, not a raw configuration file.

For PGaaS, summarize:

- Database name.
- Destination platform.
- Region and environment.
- Implementation group.
- Git repository.
- VM profile or custom resources.
- Effective CPU, memory, disk, and I/O allocation.
- PostgreSQL version.
- Number of custom PostgreSQL settings.
- Important modified settings.
- Selected shared libraries.
- Required restart or approval notices.
- Remaining validation issues.
- Final release action.

The user should understand exactly what will be requested without reading JSON.

## 15.1 Edit individual sections

Every review section must have an Edit action.

This behavior is mandatory:

**If a user clicks Edit from the final review, ARK opens only the selected section. When the user saves or completes that section, ARK returns directly to the final review.**

Do not force users to walk through all subsequent wizard steps again.

For example:

Review → Edit VM Resources → Save & Return to Review.

Review → Edit PostgreSQL Settings → Save & Return to Review.

Implement this using an explicit wizard navigation state that remembers whether the section was opened during normal forward progress or from the review screen.

Avoid relying on fragile browser-history assumptions.

If a review edit invalidates another section, return to review and prominently show the new validation issue, with a direct link to resolve it.

## 15.2 No live configuration panel

Do not display a persistent JSON or configuration preview during the wizard.

The user has intentionally rejected this design.

The purpose of Database Studio is to help users select well-explained options.

They should not need to see how those selections map to backend JSON.

Only expose technical serialization when it is explicitly part of the final output, such as the app.hsbc JSON generation screen.

---

# 16. PGaaS Completion — Release Workflow

The PGaaS journey ends with:

**Create Release**

It does not directly modify production resources when the button is clicked.

## 16.1 Initial release preparation

After the user confirms the configuration:

1. Validate all selections on the backend.
2. Verify implementation-group authorization.
3. Verify global database name availability and establish a reservation.
4. Validate the selected existing Git repository.
5. Freeze the intended configuration.
6. Resolve selected resource classes into raw PgMaker values.
7. Generate the exact PgMaker-compatible JSON.
8. Pass the immutable release specification to `ark-release-kit`.
9. Build and publish a versioned release package to Nexus.
10. Create a release record and release page in ARK.

Do not write the desired configuration into the active Git repository before the appropriate approval and release stage.

The release package must identify the intended database, repository, source revision, requested operation, approved configuration, and relevant change identifiers.

The package must be immutable once approved.

If the user changes the configuration afterward, the platform must generate a new revision or release rather than silently altering the approved artifact.

## 16.2 Unified release page

ARK should provide one release page covering the entire workflow.

The page must show:

- Release identifier.
- Database name.
- Release operation.
- Configuration summary.
- Nexus package/version.
- ServiceNow change reference.
- Approval status.
- Scheduled deployment window.
- Deployment status.
- Reconciler progress.
- Audit and diagnostic information.
- Final outcome.

All required approvals should be visible in one coherent experience, even if several underlying systems provide them.

The user should not need to understand the entire release infrastructure to follow the process.

## 16.3 Approval process

The release page must integrate with the existing ServiceNow change/release governance.

Use real approval and execution rules.

Where the current process requires three approvals, show the corresponding stages and their actual statuses.

Additional administrator approvals for exceptional resource choices may be incorporated when that policy is implemented.

Do not simulate successful approvals in production.

## 16.4 Release execution

The existing deployment system is responsible for deploying and launching the package.

The package includes a small reusable `run-release` executable.

The agreed architecture is:

- `ark-release-kit` owns shared release package generation and the reusable runner.
- The tiny runner submits the intended operation to the Reconciler.
- The Reconciler owns execution, target resolution, verification, and durable status.
- The runner waits for a terminal result.
- The deployment system determines release success or failure from the runner's result.

The runner should not contain separate database provisioning logic for every operation.

The Reconciler must use current, authoritative database and infrastructure state when resolving targets.

## 16.5 Git configuration update

After approvals and during authorized deployment, the approved configuration must be written into the selected existing Git repository.

The exact operational owner of this write—Reconciler or an existing authorized Git integration—should be decided by examining the current architecture.

The important requirements are:

- The write happens only as part of authorized release execution.
- The approved immutable configuration is used.
- The operation is auditable.
- Git credentials are not embedded in the release package.
- Repository changes are protected against overwriting newer revisions.
- Git update failures are reported explicitly.
- Retrying the release does not duplicate changes unexpectedly.

Use commit/revision checks or an equivalent optimistic concurrency mechanism.

## 16.6 Database provisioning

Once the required Git configuration is successfully applied, the release orchestration initiates provisioning through existing PgMaker mechanisms.

The Reconciler must track the operation until its defined completion conditions are met.

The process should verify that the intended database exists and that the required nodes and configuration have reached the expected state.

A successful Git commit alone is not a successful database release.

## 16.7 Final state

The release should succeed only after the operation-specific checks pass.

When complete:

- The database appears in ARK's inventory.
- Users can open its Database Profile.
- Desired configuration is available.
- Actual database and infrastructure state is displayed from existing services.
- Host Profile resource metrics appear as telemetry becomes available.

The UI should distinguish provisioning completion from telemetry availability.

Do not fail a successfully provisioned database merely because Host Profile metrics have not yet arrived.

## 16.8 Failure and retry handling

Support clear intermediate and terminal statuses.

Examples:

- Preparing package.
- Awaiting approval.
- Ready for deployment.
- Deploying.
- Applying Git configuration.
- Provisioning.
- Verifying.
- Succeeded.
- Failed.
- Outcome unknown/requires reconciliation.
- Cancelled.

The Reconciler must persist operation progress.

Use release IDs and idempotency keys to prevent accidental duplicate provisioning.

A launcher timeout or network disconnection must not automatically mean that the underlying database operation failed.

If Git was updated but provisioning failed, the release page must show the partial state and appropriate recovery information.

Do not automatically perform destructive rollback without an operation-specific recovery policy.

---

# 17. app.hsbc Completion — JSON Generation

The app.hsbc journey must not initiate a PGaaS release.

Instead, the final action should be:

**Generate Configuration**

When selected, ARK compiles the user's selections into the required `pgaas` JSON object.

The output must conform to the actual app.hsbc schema.

The agreed fields include:

- `region`
- `git_repo_id`
- `pgversion`
- `shared_library`
- `pg_config`
- `virtual_machine`

The exact structure and property names inside `virtual_machine` must be confirmed from existing app.hsbc integration code.

## 17.1 Different VM serialization

app.hsbc requires defined VM resource classes rather than raw numeric allocations.

For example, selected CPU, memory, disk, and I/O classes should be serialized in their supported class representation.

Do not substitute raw PGaaS resource values where the app.hsbc contract expects class identifiers.

## 17.2 Final result screen

Display the generated JSON only on the final screen.

Provide:

- Copy JSON.
- Download JSON.
- Clear success or error messages.
- A brief explanation of where the generated configuration is intended to be used.

Generate valid, correctly formatted JSON.

Copy must place the complete JSON document on the clipboard.

Download should produce a properly named `.json` file.

## 17.3 No provisioning or Git modification

The app.hsbc workflow does not:

- Create a database directly.
- Create a Git repository.
- Commit configuration automatically.
- Create a PGaaS release.
- Modify an existing application repository.

The user is responsible for supplying the generated configuration to the existing application workflow.

That application workflow will subsequently initiate database creation according to its own automation.

---

# 18. Update Existing Database

Database Studio must also support changing existing PGaaS database configuration.

This should not force users to repeat the entire creation wizard.

## 18.1 Entry point

Allow access through:

- Database Studio → Modify Existing.
- An existing Database Profile → Modify Configuration action.

The existing Database Profile entry point is particularly important because the user has already selected the database.

## 18.2 Loading existing state

Load:

- Database identity.
- Region/environment.
- Implementation group.
- Existing Git repository.
- Current desired VM configuration.
- Current desired PostgreSQL settings.
- Current selected libraries.
- Actual runtime configuration where available.
- PostgreSQL version.
- Relevant platform constraints.

Distinguish desired configuration from observed runtime configuration.

Git represents the intended configuration, while PgMaker/PostgreSQL and related services provide actual state.

## 18.3 Editing behavior

Display focused edit options:

- VM Resources.
- PostgreSQL Configuration.
- Shared Libraries.

Only authorized users should be allowed to apply changes.

Users should modify the section they need without revisiting unrelated steps.

## 18.4 Before-and-after comparison

Show a concise, human-readable comparison.

For example:

CPU: 4 → 6  
Memory: 8 GB → 12 GB  
`max_connections`: 200 → 300

Explain relevant operational implications, including whether a configuration change requires PostgreSQL reload, restart, or a platform-specific action.

Preserve all untouched values.

Avoid replacing a complete configuration object merely because the user edited one parameter.

## 18.5 Existing database release

Changes to an existing database should follow the same approved release architecture.

The release should contain the intended delta and sufficient configuration context to apply and verify the change safely.

Role-dependent commands must resolve the current target at execution time.

For example, the primary node may have changed since the release was prepared.

Do not assume a hostname or node role captured during review will remain valid at deployment.

## 18.6 PostgreSQL major upgrades

Treat a PostgreSQL major version change as a distinct upgrade operation.

Do not allow users to change a major version in the ordinary configuration editor unless a supported upgrade workflow exists.

Major upgrades require additional compatibility, sequencing, backup, and recovery considerations.

---

# 19. Recommended Backend Architecture

Database Studio should initially be a feature module within the existing ARK Portal backend.

Do not introduce a separate Database Studio microservice without a demonstrated requirement.

Create logical modules or services inside the existing application for the following responsibilities.

## 19.1 Configuration Catalog

Provides:

- Supported platforms and regions.
- Supported environments.
- VM size profiles.
- VM class definitions.
- Actual class-to-resource mappings.
- Approved PostgreSQL versions.
- PostgreSQL parameter catalogs.
- Approved shared libraries.
- Platform validation policies.

Catalog data must be centrally managed and versioned.

Initially, some values may be defined in controlled configuration files.

Avoid scattering the same values throughout frontend components.

## 19.2 Studio Draft Management

Supports saving, restoring, and updating incomplete configuration journeys.

Drafts should be scoped to the authenticated user and applicable ownership context.

Drafts are not approved release configurations.

Restoring a draft should trigger revalidation because supported versions, resource limits, ownership, or database-name availability may have changed.

## 19.3 Configuration Compiler

Converts the user's selections into backend-compatible desired configuration.

It should support separate output targets:

- PGaaS configuration using raw resource values.
- app.hsbc configuration using defined VM classes.

The compiler must be deterministic and testable.

A given validated set of selections should always generate the same logical configuration.

## 19.4 Validation Engine

Provides authoritative validation for:

- Database names.
- Region/environment combinations.
- Implementation group permissions.
- Existing Git repositories.
- VM resources.
- PostgreSQL versions.
- PostgreSQL parameter types and ranges.
- VM-aware policies.
- Shared library compatibility.
- Cross-setting constraints.

Reuse this engine for both initial creation and existing database updates.

Do not duplicate critical validation logic in separate backend paths.

## 19.5 Name Registry / Reservation Integration

Checks and reserves globally unique database names.

Use the existing authoritative database inventory or reservation capability if one exists.

If no atomic reservation mechanism exists, design one that is safe under concurrency.

Do not assume a frontend availability request prevents competing releases.

## 19.6 Git Integration

Responsible for retrieving repository metadata and validating the selected repository.

During approved execution, a privileged service must apply the immutable configuration to the existing repository.

Use the current enterprise Git integration and approved identity model.

## 19.7 Release Integration

Handles communication with:

- `ark-release-kit`
- Nexus
- Existing deployment infrastructure
- ServiceNow
- ARK Reconciler

The portal should aggregate and present statuses, not duplicate the responsibilities of the deployment system.

## 19.8 Host Profile Integration

Provide a lightweight aggregated endpoint for region/environment server counts.

Reuse existing host inventory metadata.

Server counts should not be interpreted as available VM placement capacity.

Future integration with Host Intelligence may allow placement recommendations, but that is outside the initial Database Studio scope.

---

# 20. Authorization and Security

Security controls must be enforced in the backend.

Requirements:

- Use existing ARK SSO.
- Reuse the existing authorization model.
- Verify implementation-group membership for database actions.
- Validate ownership on the server.
- Prevent unauthorized configuration changes.
- Prevent users from selecting unsupported resources.
- Never trust client-supplied resource or configuration policy metadata.
- Never embed Git credentials inside downloaded artifacts.
- Never embed production secrets in generated release JSON.
- Use approved workload/service identity for backend operations.
- Require authenticated service-to-service communication.
- Record release and configuration audit evidence.
- Bind approvals to an immutable release configuration.
- Prevent unauthorized modification of an approved package.
- Avoid logging sensitive configuration values.
- Apply appropriate rate limiting to name availability and repository lookup endpoints.

A user being able to view a database does not necessarily imply permission to change its configuration.

Preserve the distinction between visibility, ownership, and operational authorization.

---

# 21. Performance and Reliability

The Database Studio UI should remain responsive even when backend systems are slow.

Guidelines:

- Load reference catalogs efficiently.
- Cache mostly static metadata appropriately.
- Debounce name availability requests.
- Cancel or disregard stale lookup responses.
- Avoid unnecessary repeated Host Profile queries.
- Avoid one backend request per region tile.
- Do not fetch complete PostgreSQL catalogs repeatedly when versioned metadata can be cached.
- Use efficient list rendering for advanced settings.
- Keep validation responsive.
- Prevent unnecessary React rerenders.
- Preserve completed selections during navigation.
- Keep draft state separate from active release state.
- Provide recoverable error states for unavailable dependent services.

A temporary failure in Host Profile should not block configuration preparation.

A failure in an authoritative dependency, such as ownership validation or global name reservation, must prevent an unauthorized or conflicting release from being created.

Do not indicate that a backend operation succeeded until an authoritative response confirms it.

---

# 22. Accessibility and UX Quality

The interface must remain accessible.

Include:

- Keyboard navigation.
- Visible focus indicators.
- Correct labels for inputs.
- Accessible dialog behavior.
- Appropriate color contrast.
- Screen-reader-friendly validation feedback.
- Responsive layouts.
- Reduced-motion support.
- Clear disabled states.
- Useful error recovery instructions.

Glassmorphism effects must not compromise text contrast.

The final design should remain professional and usable at normal browser zoom levels.

Use ARK's existing theme and component standards rather than introducing an independent styling framework.

---

# 23. Mandatory Workflow and Navigation Behavior

The following rules must be preserved throughout implementation:

1. The standard creation flow is guided and sequential.
2. Advanced options are deliberately accessible but not forced onto beginners.
3. The main wizard does not show persistent JSON.
4. PostgreSQL parameter editing provides contextual explanations.
5. Inputs use controls appropriate to their data types.
6. Parameter values are validated against the selected PostgreSQL version.
7. VM-dependent configuration is reevaluated whenever VM resources change.
8. Users can return to completed steps without losing selections.
9. A normal Back action returns to the previous wizard step.
10. An Edit action from final review opens the selected section only.
11. Saving a review edit returns directly to final review.
12. Review shows plain-language configuration, not implementation-specific JSON.
13. PGaaS ends in release creation.
14. app.hsbc ends in JSON generation.
15. Existing database editing starts with the actual existing configuration.
16. No real provisioning or Git modification occurs before the authorized release stage.

These rules should have explicit automated UI tests.

---

# 24. Testing Requirements

Create meaningful automated tests.

## Configuration tests

Verify:

- Correct T-shirt size mappings.
- Correct class-to-resource conversion.
- Correct PGaaS raw-value serialization.
- Correct app.hsbc class serialization.
- Correct PostgreSQL version filtering.
- Correct library allowlist behavior.
- Correct unit conversion.
- Correct handling of missing optional values.
- Correct preservation of existing configuration during edits.

## Validation tests

Verify:

- Invalid database names.
- Duplicate database names.
- Pending/reserved database names.
- Concurrent name requests.
- Unauthorized implementation groups.
- Invalid Git repository identifiers.
- Invalid resource values.
- Unsupported PostgreSQL versions.
- Invalid numeric and enum parameter values.
- VM-aware resource violations.
- Cross-parameter conflicts.
- Invalid shared library selections.
- Resource downsizing after PostgreSQL customization.

## User experience tests

Verify:

- Complete PGaaS creation flow.
- Complete app.hsbc generation flow.
- Complete existing database update flow.
- Normal Back/Continue navigation.
- Save Draft and Resume behavior.
- Return to review after targeted edits.
- Preservation of unrelated selections.
- Correct error display.
- No unwanted persistent JSON panel.
- Responsive desktop layouts.
- Keyboard navigation and dialogs.
- Dark and light themes.

## Integration tests

Verify:

- Git repository validation.
- Implementation-group authorization.
- Host Profile server counts.
- Release package creation.
- Nexus publication.
- ServiceNow approval state.
- Authorized Git update.
- Reconciler status handling.
- Successful provisioning.
- Partial failure reporting.
- Safe idempotent retry behavior.

Use mocks only for dependencies that are genuinely unavailable during development.

Do not create hardcoded fake production responses in live execution paths.

---

# 25. Suggested Implementation Phases

Implement in small, reviewable increments.

## Phase 1 — Discovery and Technical Design

Inspect the real repository and identify existing components, APIs, configuration schemas, authentication, and deployment contracts.

Document confirmed integrations and missing dependencies.

Do not start by recreating the standalone demo.

## Phase 2 — Configuration Foundation

Implement:

- Configuration catalog.
- Versioned VM profiles.
- Class mappings.
- PostgreSQL parameter metadata.
- Validation engine.
- Configuration compiler.
- Shared types and contracts.

Establish unit tests before building complex UI behavior.

## Phase 3 — Guided Creation UI

Implement:

- Database Studio landing page.
- Platform and provisioning path selection.
- Region tiles with flags and Host Profile counts.
- Identity and implementation-group selection.
- Global database name availability.
- VM sizing.
- PostgreSQL version selection.
- Settings catalog and parameter dialogs.
- Shared libraries.
- Review page.
- Direct return after review edits.
- Draft management.

The UI should be functional and testable before real release integration is added.

## Phase 4 — app.hsbc Generation

Implement the complete JSON-generation workflow.

Verify the exact schema using real app.hsbc configuration examples.

Provide Copy and Download.

Ensure it does not initiate a release or provisioning.

## Phase 5 — PGaaS Release Integration

Integrate:

- `ark-release-kit`
- Nexus
- Existing release management
- ServiceNow
- Authorized Git update
- Reconciler
- Provisioning status

Preserve the existing change governance process.

Avoid introducing a replacement release executor when the existing deployment system already performs that role.

## Phase 6 — Existing Database Updates

Integrate Database Studio into existing Database Profile pages.

Implement focused configuration editing, desired-versus-observed comparison, before/after summaries, validation, and release creation.

## Phase 7 — Hardening

Complete:

- Authorization tests.
- Integration tests.
- Error handling.
- Accessibility.
- Performance validation.
- Responsive layouts.
- Documentation.
- Operational diagnostics.
- Production readiness review.

---

# 26. Explicit Non-Goals

Do not implement the following as part of the initial feature unless already available and directly reusable:

- New public-cloud providers.
- A completely new provisioning engine.
- A replacement for PgMaker.
- A replacement for Host Profile.
- A separate Database Studio microservice.
- Automatic Git repository creation.
- Arbitrary PostgreSQL extension installation.
- Automatic database creation from the app.hsbc JSON screen.
- Unrestricted PostgreSQL system parameter modification.
- A new release executor replacing existing deployment infrastructure.
- Automatic destructive rollback.
- Unapproved PostgreSQL major upgrades.
- Unverified capacity-based host placement recommendations.

The design should remain extensible without turning these future capabilities into mandatory current scope.

---

# 27. Acceptance Criteria

The implementation should be considered complete when the following user experiences work correctly.

### Beginner PGaaS user

A developer with limited PostgreSQL knowledge can open ARK Database Studio, choose IVM/PGaaS, select an approved region and environment, enter an available globally unique database name, select an implementation group and existing Git repository, choose an appropriately described VM size, accept managed PostgreSQL defaults, review the selections, and create a release without needing to read or manually write JSON.

### Expert PGaaS user

An experienced developer can customize CPU, memory, disk and I/O resources, browse the full supported PostgreSQL parameter catalog, select version-compatible settings, receive accurate validation feedback, configure approved libraries, review operational implications, and create a release containing the correct raw PgMaker configuration.

### app.hsbc user

An application developer can select the required configuration options and receive a valid application-compatible `pgaas` JSON document that uses defined VM classes, with Copy and Download actions and no direct provisioning.

### Existing database owner

An authorized implementation-group member can open a database in ARK, change only the desired settings, inspect a clear before/after comparison, and create an approved release without rebuilding the original configuration.

### Review editing

A user can open the final review, edit a single section, save it, and return immediately to final review without walking through the remaining wizard again.

### Release lifecycle

A user can see a release package, required approvals, deployment status, Git application progress, provisioning progress and authoritative final outcome within one ARK release page.

### Platform safety

Invalid, unsupported, unauthorized, or conflicting configurations cannot bypass backend validation and reach deployment.

---

# 28. Instructions to Claude 5.5

You are implementing this feature inside an existing enterprise application, not starting a new project.

Follow these requirements:

1. Inspect the existing ARK repository thoroughly before implementation.
2. Reuse existing components, services, standards, and integrations.
3. Do not blindly copy a previous demo or create a disconnected prototype.
4. Preserve the approved full-screen, compact-glassmorphism UX direction.
5. Favor clarity, usability, and maintainability over visual complexity.
6. Keep all backend contracts typed and validate server-side.
7. Verify actual PgMaker schemas and resource mappings before serialization.
8. Treat proposed VM T-shirt sizes as configurable policy awaiting platform confirmation.
9. Build the PostgreSQL catalog from version-specific authoritative metadata rather than maintaining an incomplete handwritten list.
10. Distinguish PostgreSQL validity, platform policy, and tuning recommendations.
11. Do not expose unapproved operations through advanced configuration controls.
12. Use the existing ARK backend rather than introducing unnecessary microservices.
13. Keep `ark-release-kit` and Reconciler responsibilities separate from UI orchestration.
14. Do not introduce direct production Git writes before the approved deployment stage.
15. Ensure both creation paths produce the correct different outcomes.
16. Add automated tests for configuration conversion, validation, authorization, and review navigation.
17. Keep existing ARK functionality unchanged unless a documented integration requires modification.
18. Do not claim unavailable backend dependencies are implemented.
19. Implement incrementally, keeping the application buildable and testable.
20. Provide concise implementation documentation for future feature expansion.

Before coding, produce a short codebase-discovery report identifying reusable components, real API contracts, confirmed assumptions, and unresolved integrations.

Then proceed through the implementation phases, completing and validating each available portion rather than stopping after proposing an architecture.

The final implementation should feel like a native ARK capability: simple for beginners, powerful for experts, informative at every decision, and fully consistent with the platform's security and release governance.

**End of handoff.**
