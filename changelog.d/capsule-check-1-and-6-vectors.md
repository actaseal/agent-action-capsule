- **`vectors/capsule/`: nine negative cases for rules of checks 1 and 6 that no other case in
  the set reaches** (147 to 156): a missing REQUIRED member, an upper-case `capsule_id`, an
  `action_type` outside the closed set, `constraints` that is not an array, a `disposition`
  without `approver` or `decision` or with a non-boolean `human_disposed`, and a `chain` with a
  malformed `parent_capsule_id` or no `relation`. No verifier changes.
