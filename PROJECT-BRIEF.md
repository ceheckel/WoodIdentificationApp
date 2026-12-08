# Wood Identification App: Project Brief

Last consolidated: 2026-10-23

## 1. Purpose and How to Use This Document

This document consolidates the initial product, data, architecture, infrastructure, and operating discussions for a wood-identification mobile application. It is intended to preserve context for the owner, future developers, and coding agents.

The project is currently in concept/prototype planning. No application, cloud infrastructure, trained model, or reference dataset has been implemented in this repository as part of writing this brief.

Status terms used throughout:

- **Confirmed:** An explicit owner decision or requirement.
- **Recommended:** A proposed implementation approach, not a final commitment.
- **Open:** A decision or parameter that still needs evidence or owner input.
- **Deferred:** A desired capability outside the initial prototype.

Later decisions in the original discussion superseded earlier ones. This document records the latest state rather than every historical alternative. In particular:

- Identification values are independent match scores, not probabilities of correctness.
- Daily identification allowances count assessments, not sessions.
- Image-quality checks run after upload and before image labeling.
- All configured image-quality failures block acceptance initially.
- Low-training-coverage species may still appear in results.
- Contributor and administrative review features are deferred until near version 1.0 or later.

Do not silently turn recommendations into requirements, fill open decisions with invented facts, or assume that a proposed AWS component has already been selected or deployed. Do not scaffold or deploy the application merely because this brief describes it.

## 2. Product Goal and Audience

### 2.1 Core Goal

Identify wood from photographs of a clean, freshly cut end-grain surface, preferably using an external phone-mounted lens around 10x magnification. Relevant visual characteristics include pores, growth-ring structure, feature thickness, striations, and other visible anatomical traits.

The primary user is a hobbyist woodworker. The owner would like accuracy eventually useful to lumber dealers and inspectors, but initial professional use is informal screening, not certification or regulatory evidence.

Not every species can necessarily be distinguished from these photographs. Genus-level results and an inability to identify are valid outcomes.

### 2.2 Platform and Product Constraints

- **Confirmed:** Android is the initial mobile platform.
- **Confirmed:** Other mobile operating systems may be supported later; avoid unnecessarily coupling server contracts to Android.
- **Confirmed:** Internet access is required for identification.
- **Confirmed:** Ordinary users must not need an account.
- **Confirmed:** Accuracy is the first criterion for moving beyond prototype; a clean, easy-to-use experience is next.
- **Confirmed:** Engineered lumber, including plywood and composites, is outside scope. Heavily modified, finished, or contaminated end grain is also excluded from the intended supported sample conditions.
- **Confirmed:** No specific quantitative release-accuracy target has been chosen.
- **Confirmed:** UI/UX design was intentionally excluded from the architecture brainstorming. Concrete capture choices recorded below are requirements already supplied by the owner, not authorization for broader UI design.

### 2.3 Team, Budget, and Early Volume

- One experienced developer, assisted by AI tools; little prior ML experience.
- AWS is the owner's familiar cloud provider. Programming languages and ML frameworks remain open.
- Prototype/personal testing: one tester and fewer than 25 identification sessions per day. This is an expected workload, not a selected assessment quota.
- Target recurring budget: $0-25/month, covering all recurring costs, not just hosting.
- Up to $50/month may be acceptable with reproducible setup/teardown for weekend development.
- Occasional cloud training expenses are acceptable. No per-run dollar ceiling has been selected; obtain approval of estimated cost before incurring training expense.
- Development should not be constrained by ordinary-user daily quotas. This does not authorize unlimited cloud spending or removal of technical safety controls.
- Local hardware: AMD GPU and 32 GB RAM. Exact GPU, Android phone, and candidate external lenses are not yet known. Do not assume CUDA or a supported AMD acceleration configuration.

## 3. Catalog Scope and Taxonomy

### 3.1 Commercial Focus

The latest scope emphasizes woods commercially available in the USA, with Canadian and Mexican commercial relevance, rather than a rigid geographic checklist. Caribbean and other geographic edge cases have not been resolved.

Earlier discussion used a North-American-native-only boundary. The owner subsequently emphasized commercial relevance over geographic boundaries. Two explicit exclusions remain: **European Ash and Bastogne Walnut must not be included in the initial catalog**. Do not infer that the later commercial emphasis automatically readmitted them or approved all imported commercial woods.

Potential future expansion includes worldwide commercial woods or a broader worldwide catalog. This is architectural headroom, not an initial delivery commitment.

### 3.2 Intended Candidate Catalog

The following preserves the owner's supplied names, excluding European Ash and Bastogne Walnut as instructed. This is a collection/planning list, not a scientifically normalized taxonomy or a statement that all entries can be distinguished visually.

- Red Alder
- Black Ash
- White Ash
- Bigtooth Aspen
- Quaking Aspen
- Basswood
- American Beech
- Yellow Birch
- Yellow Buckeye
- Butternut
- Catalpa
- Eastern Red Cedar
- Western Red Cedar
- Black Cherry
- American Chestnut
- Coffeetree
- Bald Cypress
- Box Elder
- American Elm
- Red Elm
- Balsam Fir
- California Red Fir
- Douglas Fir
- Grand Fir
- Noble Fir
- Pacific Silver Fir
- White Fir
- Hackberry
- Eastern Hemlock
- Western Hemlock
- Bitternut Hickery
- Mockernut Hickory
- Nutmeg Hickory
- Pignut Hickory
- Shagbark Hickory
- Shellbark Hickory
- Water Hickory
- Western Larch
- Black Locust
- Honey Locust
- Madrone
- Ambrosia Maple
- Bigleaf Maple
- Birdseye Maple
- Hard Maple
- Red Maple
- Silver Maple
- Oregon Myrtle
- Red Oak
- White Oak
- Orange Osage
- Pecan
- Eastern White Pine
- Jack Pine
- Loblolly Pine
- Lodgepole Pine
- Longleaf Pine
- Radiata Pine
- Red Pine
- Shortleaf Pine
- Slash Pine
- Western White Pine
- Yellow Poplar
- Coast Redwood
- Sassafras
- Engelmann Spruce
- Red Spruce
- Sitka Spruce
- White Spruce
- Sweetgum
- Sycamore
- Black Walnut
- Claro Walnut

### 3.3 Taxonomy Work Still Required

- Resolve each name to a verified scientific identity or explicit commercial group; retain the original provider label and aliases.
- Entries such as Red Oak, White Oak, and Hard Maple may denote groups rather than single species.
- Ambrosia Maple and Birdseye Maple describe characteristics, not independent species. Preserve these as attributes while establishing botanical labels.
- Names such as Coffeetree, Catalpa, Claro Walnut, and Oregon Myrtle need unambiguous mappings.
- Preserve supplied spellings as source labels, but normalize display names and aliases after verification; for example, review "Bitternut Hickery" and "Orange Osage" rather than treating their spelling as canonical taxonomy.
- Catalog scope, labels, aliases, and coverage metadata should be versioned.
- Every genus may be a fallback result, even when only one or two member species have training data.
- Broader commercial/anatomical group labels are permitted when supported. Their exact placement in the model and ranked results remains to be designed.

## 4. Identification and Result Semantics

### 4.1 Scoring

**Confirmed:** Each candidate receives an independently calculated match score from 0.0 to 1.0 inclusive. It is not an estimated probability of correctness, and displayed scores do not have to sum to 1.

For example, Oak at 0.8, Northern Red Oak at 0.7, and Ash at 0.6 are allowed as independent match scores. A score of 0.8 must not be described as an 80% chance of correctness.

The owner sometimes used the word "confidence" for these values. In technical contracts and documentation, prefer "match score" to avoid reintroducing the earlier probability interpretation. Independently calculated scores are not necessarily statistically independent; genus and species evidence can be related.

Score comparability across candidates and taxonomic levels must be evaluated. A shared numeric range alone does not make independently trained outputs comparable.

### 4.2 Ranked Results

- Return zero to five qualifying candidates.
- Include only candidates above the application/service-level threshold; do not fill empty positions with weak candidates.
- Sort in descending score order, not by taxonomic specificity.
- Genus and species results may both appear, even when one contains the other. Do not suppress an Oak genus result merely because Northern Red Oak also appears.
- Thresholds are application-level configuration, never suggested by users or configured per user.
- The actual threshold value, equality-at-threshold convention, and score-normalization method are open.
- Genus-level identification counts as a successful identification.
- A low-training-coverage species may rank first if it has the strongest qualifying score. Flag limited training coverage separately; do not hide the species solely because there are few specimens.
- Do not label sparse-data results as well-validated probabilities or imply that a coverage flag quantifies error.

### 4.3 Inconclusive Assessments and Follow-ups

- All accepted images selected for an assessment are considered together, producing one combined ranking.
- No qualifying candidate yields "unable to identify".
- Do not expose separate "outside supported catalog" and "ambiguous known candidates" outcomes. The owner does not want an unsupported claim that the app knows the specimen is outside the catalog.
- Internal diagnostic codes may distinguish causes when defensible, but must not be treated as verified botanical diagnoses.
- Poor image quality is reported explicitly and separately from identification uncertainty.
- An inconclusive assessment does not force an immediate second photograph. Keep the session open and allow the user to add images.
- Users may also add images after a successful identification to seek a better assessment. More evidence can increase or decrease match scores.
- At the ten-accepted-image cap, an inconclusive attempt is final for that session. Another attempt requires a new session, preferably with new pictures.
- Image-only inference is the initial design. Optional origin, supplier claim, density, and similar context may be recorded when appropriately supplied, but must not influence initial inference. Any later use requires evaluation and a deliberate design change.

## 5. Sample Preparation and Capture

### 5.1 Preparation and Optics

- A clean, fresh cut made with a sharp blade is required.
- Dabbing end grain with water is optional; record wet/dry state per image.
- Strongly recommend an external phone-mounted lens around 10x.
- Training collection will use one or more specific lenses. A tested/recommended lens list is desirable, but users may use other lenses on a best-effort basis.
- External lens detection must not be attempted or assumed. Lens information is user-supplied.
- Existing photographs may be imported; they must meet the same preparation and quality requirements as in-app captures.
- End-grain evidence drives the initial identification. Face-grain photographs are optional supporting views, not mandatory for the normal identification path.

### 5.2 Image Labels

After upload and quality acceptance, users label each image:

- Surface: end grain or face grain; do not infer view type automatically.
- Condition: dry or wet.
- End-grain magnification: 1x, 10x, other/freeform, or unknown.
- Face grain: assume 1x; do not require a magnification selection.

The owner specified per-image choices for surface and wet/dry state and a magnification selection menu. Broader UI implementation is outside this brief.

### 5.3 Counts, Formats, and File Size

- Maximum five accepted photos in an initial upload batch, plus up to five in follow-up, ten accepted photos total per identification session including contribution follow-ups under that session's cap.
- If more than five are selected at once, let the user choose which five to submit. Explain the limit and that magnified end-grain images are preferred over face-grain or unmagnified views. Do not choose automatically.
- Failed quality-check images can be replaced and do not count toward accepted-image limits.
- JPEG, PNG, and other common image formats should be supported. The exact allowlist, HEIC/WebP support, animation handling, and decoder dependencies are open.
- Initial maximum upload size: approximately 20 MB per image, configurable after real-image testing. Define exact byte units during implementation.
- Preserve diagnostic detail. Recommended: retain full-resolution reference originals and derive processing copies experimentally rather than aggressively shrinking all inputs.
- Recommended for controlled reference collection: measure physical field of view with a scale where practical. Nominal 10x magnification does not establish resolved detail or anatomical scale. This is not a mandatory ordinary-user capture requirement.

### 5.4 Quality Gate and Processing Order

Latest agreed sequence:

1. Check remaining daily allowance before investing in uploads.
2. Upload a sanitized image copy to temporary server staging.
3. Run quality checks before users label the images.
4. Report the checks that failed, with actionable reasons.
5. Accept only passing images; allow replacements for failures.
6. Collect image labels and submit a combined assessment.

Quality checks include blur, insufficient resolution, glare, and poor exposure. **Every configured failure blocks acceptance initially**; the owner may reconfigure this later. Passing the quality gate must not be presented as proof that preparation, species, or physical detail is correct.

Earlier suggestions to check quality before upload were superseded. Post-upload checks intentionally consume upload bandwidth. Their processing cost still needs technical abuse controls.

Recommended: make thresholds and blocking/warning modes configurable and versioned; tune against actual capture equipment. Do not invent minimum pixel dimensions or blur thresholds before experimentation.

## 6. Privacy, Metadata, and Local Data

### 6.1 Consent and Sanitization

- Persist the metadata opt-in/opt-out preference across uploads, with the ability to change it in settings.
- Changes apply to future requests only; turning consent off is not a retroactive metadata-deletion request.
- Strip embedded EXIF from both captures and imports, regardless of consent.
- With consent, extract only approved useful fields into explicit metadata rather than forwarding raw EXIF.
- Agreed useful fields: device model, image dimensions, user-selected magnification, and capture timestamp when available.
- Do not automatically collect GPS. Optional harvest/location provenance for training is separately supplied and consented.
- Other metadata is not automatically permitted because it exists; add fields only for a defined purpose.
- Collect no optional device/lens/capture metadata without consent. Required user-provided view/magnification labels and technical dimensions needed to decode and validate an image are distinct from optional telemetry; define their treatment clearly during implementation.
- Consent for a training submission must explain separate retention, possible indefinite approved retention, expert review/sharing, and potential commercial training use.

Recommended: sanitize/re-encode on the client before transmission and defensively validate/sanitize server-side. Apply orientation before removing EXIF so pictures are not inadvertently rotated. Image decoders should inspect content, not trust filename extensions, and enforce decoded-pixel limits as well as compressed-byte limits.

### 6.2 Client Storage

- Keep a client-side copy of photos and identification data in app storage; the server receives a copy.
- Local history does not depend on fetching the server copy just before expiry.
- Users may clear local cache, storage, and history at will.
- Exclude app data from Android device backups. Implementation must account for supported Android backup/transfer mechanisms rather than assuming a single setting covers every case.
- Local deletion does not implicitly withdraw an approved training contribution.
- Original history functionality was initially deferred; the later local-copy requirement establishes the storage direction. The exact prototype history feature scope remains open without authorizing broader UI design.

## 7. Anonymous Access and Daily Allowances

### 7.1 Identity and Reset

- Ordinary identification requires no account.
- Generate a random installation ID for anonymous rate limiting.
- Clearing app data or reinstalling may generate a new ID and reset that installation's allowance; the owner accepts this limitation.
- Daily limits reset at UTC midnight for everyone.
- The actual daily assessment allowance has not been selected. Do not confuse anticipated sessions/day with the quota.
- Trusted contributors require accounts, but are a deferred feature. Administrators require authenticated access.

### 7.2 Assessment-Based Accounting

**Latest confirmed change:** count each new assessment, not each session. Session-only accounting could be abused by replacing photos with a different board while reusing the same session.

- Perform an early quota check when opening a session; block before uploads if no allowance remains.
- Recommended: also check before follow-up upload work and atomically reserve an allowance at assessment submission. An opening check alone cannot prevent concurrent requests from exceeding the limit.
- Every new combined-image assessment consumes one allowance, including follow-ups after successful or inconclusive results.
- A completed "unable to identify" assessment consumes an allowance.
- Retries of the same assessment consume no additional allowance.
- Refund/release the assessment reservation if a service failure or processing timeout prevents completion.
- Keep image-count limits separate from assessment quotas.
- Recommended: reuse a completed result for an identical assessment input snapshot and configuration, within authorized session boundaries, rather than repeating inference.
- Recommended: make accounting updates and refunds idempotent; associate them with the original UTC quota day, even if completion occurs after midnight.
- Technical upload-attempt, byte, queue, and concurrency limits remain necessary because rejected uploads and retries also cost money. Values are open.

## 8. Asynchronous Jobs, Retries, and Sessions

- Analysis is asynchronous from submission, not moved to the background only after a delay.
- Return a job identifier promptly; a worker performs analysis independently of the mobile request.
- Closing the client must not cancel the server job. The client retrieves its status/result when connected again.
- Use exponential-backoff retries for temporary failures. Recommended: add jitter and bounded retries.
- Initial configurable hard processing limit: **60 seconds per assessment**, measured from worker processing start, excluding queue wait.
- The earlier goal of roughly 60-second results is not an end-to-end guarantee; upload, queue wait, quality checks, and retry delays affect turnaround.
- No unbounded timeout retries. Worker termination, queue redelivery, and refund behavior must not create duplicate results or repeated charges.
- Maintain assessment identities/indexes within a session; retries keep the same logical assessment identity.
- Recommended: immutable assessment snapshots include accepted image IDs/content hashes, labels, model version, and processing/scoring configuration.
- Follow-ups produce new assessment records; late completion of an older job must not overwrite the latest assessment.
- Pin a session to one model version. Recommended: also pin compatible preprocessing, quality/scoring rules, taxonomy, and threshold configuration so ordinary configuration changes do not silently alter comparisons.
- Defective-model retirement is an explicit exception to pinning, described in the release section.

## 9. Retention and Permanent Collections

| Data class | Retention decision |
| --- | --- |
| Ordinary identification sessions, all users | No more than seven days from session creation |
| Photos, results, failure/inconclusive diagnostics, associated collected session metadata | Covered by the same session deadline |
| Client-local copies | Retained locally until cleared by the user; no device backup |
| Pending/rejected training submissions | Up to 90 days from submission, not extended by follow-ups |
| Approved reference/training material | Indefinite retention |
| Model artifacts | One latest-ten policy across all versions, with dependency protection proposed below |
| Lightweight release/provenance records | Long-lived traceability recommended even after model artifact deletion |

- Seven-day retention applies to trusted-user analysis sessions too. Only an explicitly submitted, separate training copy follows training retention.
- Retain successful, failed, and inconclusive cases and their assessment diagnostics for debugging, subject to the deadline.
- Additional session photos do not extend the seven-day clock.
- Session retention should cover recoverable copies, derived images, logs, failed-job payloads, and backups where they contain collected ordinary-user data. Do not claim seven-day deletion while leaving the same data in a second system.
- A prior suggestion to immediately delete quality-rejected staged images was not explicitly settled. Define their shorter staging policy without violating the agreed debugging/maximum-retention requirements.
- S3 lifecycle expiration and DynamoDB TTL are asynchronous, not exact-deadline enforcement. Recommended: scheduled cleanup with a safety margin, retries, and overdue-deletion monitoring.
- Permanent reference data should use S3 durability and explicit deletion safeguards. The owner does not request a separate backup system at this stage.
- S3 durability alone does not protect against authorized deletion or overwriting. Versioning, restricted deletion, and any stronger protection require explicit configuration, cost assessment, and separation from short-retention data.

## 10. Reference Data and Specimen Identity

### 10.1 Source and Collection Intent

- The owner intends to obtain physical verified specimens, likely through universities or colleges of forestry; no collection has been selected yet.
- The owner states providers will allow photography and training for a potentially commercial product; providers will be credited. Record the permission and attribution terms when acquiring specimens.
- At collection time, aim to collect the complete available image/metadata set for each available species, not only a minimal end-grain subset.
- Target at least ten physical samples per species, with at least five photos per sample:
  - At least three distinct 10x end-grain views.
  - At least one 1x end-grain overview showing growth-ring context.
  - At least one 1x longitudinal face-grain photograph.
- Scientific name is important; harvest location and other provenance may be unavailable.
- The owner does not require confirming tree independence or supplier distribution. Do not make those prerequisites to data collection.
- Keep specimen photos together in evaluation partitions. Unknown relatedness limits evaluation claims; fifty photos of ten pieces are not fifty independent physical samples.
- The ten-sample target is a collection goal, not an automatic guarantee of accuracy, a compulsory species-publication gate, or fifty independent training specimens.

### 10.2 Stable Identifiers

- Each physical sample receives a UID; all its images and metadata link to it.
- The owner suggested a label such as `<sample-provider-name>-<genus>-<species>-<hash>`.
- Recommended: use an opaque immutable primary identifier and store a human-readable provider/taxonomy label separately, so corrections do not change identity. Exact UID format is open.
- Where known, relationships between pieces can be recorded, but tree/source relationships must not be required when unknown.
- Image IDs, assessment IDs, specimen IDs, and contribution IDs represent different things; do not collapse them into one overloaded session identifier.

## 11. Deferred Trusted Contributions and Review

This section preserves desired near-1.0-or-later behavior. It is not part of the first identification prototype.

### 11.1 Trust and Submission

- Trusted contributors have accounts so contributions can be attributed and trust revoked.
- A possible qualification approach is a quiz on known specimens; exact qualification rules are deferred. Passing a quiz does not by itself establish submitted ground truth.
- Revoking trust does not automatically delete or approve existing pending submissions. They remain reviewable until reviewed or expired.
- Explicit training-submission opt-in creates a separate retained copy and record; it must not silently extend an ordinary session.
- Minimum submission: a usable 10x end-grain photograph of a clean fresh cut plus the proposed identification.
- Additional 10x views, 1x end grain, 1x face grain, and available metadata are strongly recommended but not all mandatory.
- Pending submissions may be withdrawn before approval. Exact handling of mixed approved/unapproved batches should be specified without revoking already-approved material.
- Approved submissions cannot be voluntarily revoked under the intended contribution terms. Record clear permission and consent; this policy does not override applicable legal obligations or correction needs.

### 11.2 Admin Console and Reviewer Roles

- Build a web-based admin console as a separate infrastructure/application stack.
- Only the owner initially approves, but design authorization for designated reviewers later.
- Console capabilities: see all submission details, approve with signature/audit fields, reject with reasoning, request additional images/information, and forward selected material for expert opinion.
- Approval signature includes authenticated approver identity/name, timestamp, approved specimen label, and supporting review details. It is an application audit record; no legal digital-signature system has been requested.
- Recommended: strong authentication/MFA, role-restricted APIs, and audited transitions rather than direct browser access to databases/buckets.

### 11.3 Expert Review

- Expert confirmation is required for production approval.
- Experts will likely respond in freeform email. The reviewer is responsible for recording the interpretation and closing/updating the request; automated email parsing is not required.
- A qualified expert opinion may support approval at the taxonomic level actually supported.
- Preserve the contributor-proposed ID, expert opinion, and reviewer-approved label separately. The expert-supported label supersedes the contributor's proposed ID; reviewers may choose a different or broader label with traceable reasoning.
- Expert sharing uses an unguessable, expiring, read-only secure link without expert authentication for the beta design. Attachments may be a fallback, not an assumption that email copies can be revoked.
- Owner suggested 14 or 21 days for expert links. A 21-day default was recommended but not explicitly finalized.
- Do not reveal the expert's identity in contributor notifications. Expert identity/evidence may still be needed in restricted audit records.
- Development may bypass expert confirmation only on submissions in the development environment. Production must not accept that bypass.

### 11.4 Workflow, Confirmation Levels, and Additional Data

- Track workflow status separately from taxonomic confirmation: for example, pending review, awaiting expert, awaiting submitter, approved, rejected, expired/closed.
- Record genus/species confirmation explicitly. Species confirmation implies a genus relationship, but a proposed species is not confirmed merely because its genus is supported.
- Genus-confirmed images are eligible for genus-level training only.
- When both levels are confirmed, make the images available to both corresponding dataset views.
- Later species confirmation attaches to the same specimen and can enable species-level training without editing old immutable genus dataset releases.
- Each approved image receives its confirmed specimen labels and retains its surface/view type. Additional unreviewed images do not automatically inherit training eligibility.
- Follow-up photos/information remain linked to the same contribution/specimen with original and later evidence preserved.
- New information before expert confirmation must be visible to the expert when reviewing. Information after species confirmation need not automatically reopen expert review, but new images require reviewer approval before training use.
- Store follow-ups as separately reviewable batches, independent of the expiring ordinary identification session.
- Unapproved additional data expires under the original contribution's remaining 90-day window. Previously approved data remains retained and eligible.
- Open edge case: define how to accept new evidence after that original window has ended, without silently extending the old retention deadline.
- Corrections to approved metadata/attribution are allowed with audit history. Label updates affect future releases, not past dataset snapshots.
- If evidence is insufficient and the submitter does not respond, allow expiration rather than requiring immediate rejection. At expiry, close as expired and notify the contributor.

### 11.5 Notifications

- Separate audience-appropriate notifications for administrators and submitters when a contribution is received.
- Contributor events include receipt, forwarded for expert review, information requested, and outcome/expiry. Do not name/identify the expert.
- Support both email and in-app notifications for contributors, independently disableable/re-enableable. Current review status remains available even when notifications are disabled.
- Weekly reminders only while waiting on the submitter. Do not generate submitter reminders while waiting on an admin or expert.
- Final closure notice on expiry, respecting the notification preferences and any later-defined mandatory-message policy.
- Admin alerts should preferably be in-app; AWS SNS email is an acceptable implementation option. Email implementation/service choice is not final; do not assume SNS is the selected transactional contributor-email service.

## 12. Model Design, Evaluation, and Release Management

### 12.1 Modeling Direction

Recommended, not yet selected or implemented:

- Start with pretrained image models/transfer learning rather than training a large vision model from scratch.
- Keep training separate from inference and from submission approval.
- Use explicit view information and view-aware processing so end-grain and face-grain characteristics are not treated as interchangeable.
- Aggregate evidence across a specimen's assessment images; repeated photos of one area should not create artificial confidence through naive independent-vote assumptions.
- Benchmark simple baselines before adding complex multi-view architectures.
- Genus-only labels require a training method that does not fabricate species ground truth. Separate heads, masked losses, or dataset views are candidate approaches, not finalized architecture.
- Support independent genus/species match outputs and evaluate their comparability for one shared threshold.
- Do not assume a general-purpose vision-language model provides dependable wood anatomy expertise.

### 12.2 Training Execution

- Training is manually initiated; approving submissions does not start it.
- Local versus cloud training is unresolved. Benchmark actual hardware first.
- Recommended: a reproducible command/configuration and portable environment so either location can run the same pipeline.
- Cloud training should be temporary, explicitly cost-approved, and shut down automatically. No permanent GPU service is authorized.
- Record dataset release, code revision, configuration, relevant seeds/dependencies, and output checksums for each run.

### 12.3 Evaluation and Deployment Approval

- Every deployed new model requires explicit owner/authorized approval.
- Technical validity checks must pass; identification-quality results inform human approval rather than enforcing an arbitrary accuracy gate initially.
- Technical examples: artifact loads, compatible input/output schema, finite scores in range, required preprocessing available, and deployment runtime compatibility.
- Produce a comparison report against the current deployed model using the same versioned held-out evaluation set where possible.
- Report species and genus ranking performance separately, correct identity inclusion in returned top-five results, wrong qualifying results, inconclusive rates, and per-class regressions.
- Include counts alongside percentages, especially for sparse classes; do not present small-sample accuracy as precise.
- Test capture/view variations, low-coverage classes, and unfamiliar woods when data permits.
- Measure runtime latency, memory, and estimated cost, not just offline ranking accuracy.
- Evaluate independently calculated score comparability; do not describe scores as calibrated probabilities.
- Avoid using training or routinely exposed qualification examples as a supposedly independent final test set.
- Exact metrics, reference splits, acceptance targets, and model architecture are open and should be chosen after the capture pilot.

### 12.4 Versioning, Retention, Rollback, and Defects

- Version datasets and models so approved inputs can be traced to training releases and resulting models.
- Use immutable dataset manifests referencing exact image/label revisions and approvals. Corrections enter later releases rather than rewriting earlier provenance.
- Keep one model-version retention limit across all versions, without separate successful/unsuccessful policies. Initial proposed number: latest ten artifacts.
- Recommended safety exception: do not delete the active model, designated rollback model, or one pinned to an unexpired session. This may temporarily exceed ten; the owner has not separately finalized that exception versus a hard cap.
- Retain historical specimen/assessment tags even if the model artifact no longer exists. Artifact deletion must not erase previous identifications.
- Recommended: keep small release records, artifact checksums, dataset references, evaluation/configuration, and approval history after weights are removed. Traceability does not guarantee that a deleted model can be rerun.
- Administrators may retire a seriously defective model and invalidate affected open assessments/sessions for reassessment with a replacement.
- Preserve the superseded result and replacement relationship rather than silently overwriting history.
- Expired server photos cannot be used for reassessment; the client would need to resubmit its local copy. Offline histories cannot receive immediate defect updates.

## 13. Provisional Application and AWS Architecture

No technology selection below should be interpreted as already implemented. Prefer the smallest design that proves capture quality, useful identification, and sustainable cost.

| Responsibility | Current recommended starting point | Status/caveat |
| --- | --- | --- |
| Android capture/client | Kotlin and CameraX | Recommended; no framework commitment yet |
| API implementation | Python with FastAPI or similarly small Python API | Recommended; evaluate serverless integration |
| Request entry | API Gateway HTTP API and Lambda | Recommended for low idle use |
| Private image objects | S3 with short-lived signed uploads | Recommended; separate retention classes |
| Sessions/jobs/quotas | DynamoDB | Recommended for access-pattern simplicity; PostgreSQL was an earlier alternative |
| Analysis queue | SQS | Recommended; idempotency still required because deliveries can repeat |
| CPU inference worker | Container-image Lambda if benchmarks fit | Conditional; Lambda has no GPU |
| Cleanup/reminder scheduling | EventBridge schedules and small workers | Recommended; deletion verification still needed |
| ML framework | PyTorch/transfer learning | Recommended, not mandated; assess AMD/CPU support |
| Infrastructure as code | AWS CDK or Terraform | Choice open |
| Deferred admin website | Separate stack using authenticated APIs | Confirmed separate stack; hosting/auth details open |

Avoid unnecessary fixed-cost services for the prototype: Kubernetes, NAT gateways, load balancers, always-on databases, or permanently provisioned GPU endpoints. This is a cost-driven recommendation, not a claim that these services can never be needed.

AWS pricing has not been quoted or validated in this brief. Staying under budget is conditional on actual inference benchmarks, request/upload volume, storage, logs, egress, and training. AWS budget alerts notify; they are not guaranteed hard spending caps.

### 13.1 Environment Isolation

- Use the same AWS account with distinct environments, as isolated as practical.
- Separate resources, roles, naming, configuration, and data access by environment.
- Infrastructure must be reproducible for setup/teardown.
- Protect permanent reference data and manifests from ordinary development teardown.
- A separate runtime/data-stack boundary is recommended, not a requirement to delete permanent data every weekend.
- Keep development expert-confirmation bypass and ordinary-quota exemptions out of production.
- Separate stacks in one account are not equivalent to separate account security/billing boundaries.

### 13.2 Security and Operational Recommendations

- Private buckets; scoped, short-lived upload/download authorization. Installation IDs are quota identifiers, not sufficient authorization to read another session.
- Server-enforced size/count limits and file inspection; safe decoding limits for malformed/oversized images.
- Minimize identifiers in logs and never log signed links, credentials, raw images, or unnecessary EXIF/PII.
- Reserve/complete/refund quota atomically and handle duplicate job delivery safely.
- Monitor failures, timeouts, overdue deletion, queue buildup, and estimated spend without indefinite ordinary-session telemetry retention.
- Disable public assessment admission when an operator-configured spend/processing safeguard is reached; exact policy remains open. Keep development behavior distinct.
- Use explicit least-privilege interfaces between the deferred admin stack and shared data services.

## 14. Suggested Delivery Phases

This sequence is recommended, not a committed schedule.

### Phase A: Capture and Data Feasibility

- Identify the available phone, lens, GPU, and physical specimen sources.
- Normalize catalog entries and verify provider permission/credit requirements.
- Create a separate detailed collection checklist/protocol when requested. This brief preserves requirements but is not that field checklist.
- Collect the complete available data per species during collection opportunities; do not require the owner to limit collection to a small cohort.
- Use a manageable subset for initial modeling experiments while preserving the intended broader catalog.
- Test whether diagnostic features survive capture, sanitization, normalization, and resizing.

### Phase B: Offline Identification Baseline

- Build specimen-linked data ingestion and view-aware baselines.
- Establish evaluation splits with known specimen grouping and document unknown provenance limitations.
- Compare model ranking, genus fallback, limited-data behavior, and scoring thresholds.
- Benchmark local training and CPU inference; obtain estimates before cloud runs.

### Phase C: Personal End-to-End Prototype

- Android capture/import, local copies, explicit image labels, and metadata preference.
- Server-side blocking quality gate, asynchronous combined-image assessment, retries, and 60-second processing limit.
- Top-five thresholded independent match scores and inconclusive behavior.
- Assessment quotas, accepted-image caps, seven-day deletion, and infrastructure teardown safeguards.
- Manual model approval and reproducible versioned releases.

### Later Alpha/Beta and Near-1.0 Work

- Use measured identification accuracy to decide readiness; no release accuracy number has been selected.
- Expand testing across capture equipment and specimens, then address UX deliberately as a separate workstream.
- Add trusted-account qualification, explicit contributions, expert review, separate admin stack, notifications, appeals/corrections, and dataset approvals near 1.0 or later.
- Revisit international catalog expansion or other mobile platforms only when justified.

## 15. Open Decisions and Evidence Still Needed

- Exact phone, GPU, operating ML environment, candidate external lens, and resolved anatomical detail.
- Canonical catalog identities, commercial groups, and remaining geographic/commercial boundary cases.
- Model architecture, view aggregation, genus-only training strategy, and comparable independent scoring method.
- Quantitative prototype/release accuracy goals, held-out data availability, and threshold selection.
- Supported format allowlist, minimum resolution, compression/normalization, and calibrated quality thresholds.
- Exact daily assessment allowance, upload-attempt limits, retry policy, queue-age limit, and spend cutoff.
- Whether reservations begin only at assessment submission as recommended, and treatment of unfinished work at UTC reset.
- Staging retention for rejected images and concrete deletion verification across logs, object versions, queues, and metadata.
- Prototype scope of local history, Android permissions/backup behavior, and user-initiated server-session deletion.
- Cloud training per-run approval ceiling and final AWS deployment/runtime/IaC choices.
- Final UID format and treatment of unavailable provenance; no tree-independence prerequisite.
- Exact model retention cap and protected-version exceptions.
- Deferred contributor authentication/qualification, role assignment, expert-link lifetime, and notification services.
- Deferred follow-up handling after an original 90-day contribution window ends, and withdrawal of unapproved additions to partly approved records.
- Administrative privacy/consent wording, external expert sharing, provider license/attribution records, and any legal requirements before public launch.

## 16. Guidance for Future Work

Start from the latest owner request and the relevant confirmed requirements, not from every possible future feature. The immediate uncertainty is whether available capture hardware and verified specimens support useful identification at acceptable cost.

Do not block progress on unknown tree provenance, force ordinary-user accounts, silently use contextual facts for initial inference, reinterpret match scores as probabilities, hide low-coverage species by default, or reintroduce session-only quotas.

When implementing, keep changes narrow, validate the touched behavior, and update this brief when the owner changes a decision. Keep scientific limitations and experimental evidence explicit rather than filling gaps with confident claims.
