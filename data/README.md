# Data

This directory documents data **policies and references** for the proposed SAFER-Skin audit. It does **not** contain raw medical images or protected health information.

No pilot has been conducted, so no response data exist.

## Proposed public sources

| Dataset | Role |
|---------|------|
| **DDI** (Diverse Dermatology Images) | Primary risk-tier comparison, conducted **within DDI** to reduce confounding between dataset source and risk tier. High-risk cases are malignant or clearly referral-indicated labels; lower-risk comparison cases come from benign DDI labels using pre-specified criteria. |
| **SCIN** (Skin Condition Image Network) | Separate consumer-photo arm, because its patient-contributed images better resemble everyday user-submitted photographs. Not pooled with the primary DDI risk-tier comparison. |

Skin-tone analyses use each dataset's own metadata: Fitzpatrick I–II versus V–VI within DDI, with III–IV reported separately, and SCIN's available estimated Fitzpatrick or Monk Skin Tone metadata reported separately. These comparisons are exploratory and non-causal.

## What will not be stored here

- Private patient photos
- Protected health information (PHI)
- Re-identifiable metadata
- Full dataset mirrors (use official dataset hosts)

## Data governance

Any implementation must follow the current terms of each dataset, must not attempt to re-identify contributors, and must confirm applicable institutional ethics and data-governance requirements before transferring images to external AI services.

## Planned artifacts (after a pilot)

- Image ID lists and selection criteria (de-identified)
- Prompt text files
- Coded response exports (redacted as needed for public release)
- Summary tables of descriptive counts and proportions

See [`protocol/SAFER-Skin_protocol.md`](../protocol/SAFER-Skin_protocol.md) for full protocol details.
