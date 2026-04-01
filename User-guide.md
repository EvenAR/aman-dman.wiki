# WIP

<img width="633" height="240" alt="image" src="https://github.com/user-attachments/assets/c055a6ca-2a0c-443b-9a03-5653ec496b0f" />

## Important concepts (not everything here is implemented yet)

### Feeder fix

A feeder fix is a metering point of interest. It can be the first fix on a sequencing leg or a point just outside the TMA (e.g., a STAR entry point). Typically, the ACC monitors a timeline for the feeder fixes within his/her area of responsibility and receives time advisories from the AMAN. The ACC may act on these advisories before handing the aircraft over to the APP controller.

### Sequencing horizon

Aircraft are displayed on the timeline based on their Scheduled Time Over (STO) at either the feeder fix or the runway threshold.

Ideally, the STO matches the Estimated Time Over (ETO), but it may be adjusted to ensure sufficient spacing on final. When there is a significant difference between STO and ETO, a time advisory is shown to the controller:
- TTL (time to lose)
- TTG (time to gain)

Within the sequencing horizon, the landing order is still uncertain and is frequently updated based on comparisons of each aircraft’s ETO.
#### Direct routings

When an aircraft is given a direct routing to the IAF (merge point) or IF, the following applies:
- Feeder fix timeline: 
  - The label is moved from the feeder fix STO to the ETO abeam the feeder fix.
  - TTL/TTG is hidden, since the aircraft is no longer planned to cross the feeder fix at STO, but instead at ETO.
- Runway timelines: 
  - The label remains at the runway threshold STO. 
  - TTL/TTG is still displayed.
- Connection line to the timeline:
  - A triangle (▶) appears, pointing toward the label.
- Calculation: Actual ground speed is used to calculate the ETO at the feeder fix and runway threshold, instead of predicted ground speed.

Any other direct routing to an RNP AR (STAR) point:
- A circle (●) will appear next to the aircraft label

### Locked/frozen horizon

In a point merge system, the frozen horizon is typically located within the sequencing leg (fan). At ENGM, this is approximately 19 NM from the merge point (IAF). When an aircraft reaches this phase, the landing order is locked.

### Modifying landing sequence

The landing order can be modified by dragging a label in the AMAN user interface. Once moved, the label becomes locked at its new position on the timeline and will no longer be automatically updated or resequenced if the ETO changes.

A filled square symbol (■) next to the label indicates that it is locked.

