# Decision: how many passages ask sends
Choice: 3
Why: Run k5 matched k3 (hit_rate 1.0 and abstain_share 1.0 in both), so 5 passages added no hits or abstentions; I keep k=3, whose answers I marked right (marked_right_share 1.0), because it gives the model less text to read for the same result.
Runs compared:
- k3: hit_rate 1.0, abstain_share 1.0, marked_right_share 1.0
- k5: hit_rate 1.0, abstain_share 1.0, marked_right_share none
Written: 2026-12-18T15:35:49Z
