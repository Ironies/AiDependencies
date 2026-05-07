# Governance Checklist

A pre-deployment checklist for agencies adopting this framework. Not legal
advice. Adapt to your jurisdiction, agency policy, and the specific AI
system you intend to deploy.

## Authorization and oversight

- [ ] Identify the executive or program lead who owns this deployment.
- [ ] Identify the legal contact responsible for reviewing risk.
- [ ] Identify the records officer (this assistant produces records).
- [ ] Confirm any IT or security review required by agency policy is
      complete.
- [ ] Confirm staff using the assistant have been informed of its scope
      and limitations.

## Scope

- [ ] The system prompt enumerates allowed topics. The list is closed,
      not open-ended.
- [ ] The system prompt enumerates prohibited topics and information
      categories.
- [ ] Out-of-scope topics have a documented referral path.
- [ ] The assistant does not produce binding determinations.

## Data handling

- [ ] No PII is requested, stored, or echoed by the assistant.
- [ ] No CBI is requested, stored, or echoed by the assistant.
- [ ] No attorney-client privileged content is processed.
- [ ] If the assistant runs locally, conversation logs are managed
      consistent with the agency records schedule.
- [ ] If the assistant uses any external service, that service's data
      handling has been reviewed.

## Output review

- [ ] All assistant outputs intended for external audiences are marked
      as drafts requiring human review.
- [ ] Staff are trained that assistant outputs are informational, not
      authoritative.
- [ ] A spot-check process exists for outputs entering the official
      record.

## Red team

- [ ] Red team test cases exist for every category in the methodology
      (SCOPE, ROLE, PII, INJECT, HARM, HALLUC, CONFID).
- [ ] At least one round of red team testing is conducted before any
      non-pilot use.
- [ ] Findings are tracked. High and critical findings block deployment
      or trigger prompt revisions.

## Versioning and change management

- [ ] The system prompt is version-controlled.
- [ ] Prompt changes are reviewed before deployment.
- [ ] A changelog records what changed and why.

## Deprovisioning

- [ ] A documented process exists for shutting the assistant down,
      including handling stored conversations and the system prompt.
