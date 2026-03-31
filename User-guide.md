# WIP

<img width="633" height="240" alt="image" src="https://github.com/user-attachments/assets/c055a6ca-2a0c-443b-9a03-5653ec496b0f" />

## Important concepts (to be implemented)

### Feeder fix

A feeder fix is a metering point of interest. STAR starting points are typically used as feeder fixes. Typically ACC will monitor these and will act upon time advisories given by the AMAN before handing the aircraft over to the APP controller.

### Sequencing horizon

Aircraft are shown on the time scale based on the feeder fix or runway threshold STO (Scheduled Time Over). Ideally the STO is identical to the ETO (Estimated Time Over), but will be adjusted if needed to achieve sufficient spacing on final. When STO and ETO differs significantly, a time advisory will be shown to the controller (TTL - time-to-lose or TTG - time-to-gain).

In the sequencing horizon the landing order is still uncertain and the sequence is frequently updated by comparing the ETO for each aircraft.

#### Direct routings

When aircraft has been given a direct routing to a fix beyond the feeder fix (e.g. IAF or IF), the following will apply:
- Feeder fix timelines: 
  - label will be moved from STO at feeder fix, to _ETO abeam_ feeder fix. 
  - TTL/TTG will be hidden since aircraft is no longer planned to pass feeder fix at STO, but instead it should pass at ETO.
- Runway timelines: 
  - label will remain at runway threshold STO. 
  - TTL/TTG will still be there.
- Line connecting the label to the time scale:
  - A triangle will appear pointing towards the label (▶). This indicates that the aircraft has been assigned a direct to the IAF, IF or another RNP AR point.
- Calculation: ground speed will be used instead of performance data to calculate ETO.

### Locked/frozen horizon

In a point merge system frozen horizon is typically within the sequencing leg (fan). At ENGM this is around 19 NM from the merge point (IAF). When aircraft reaches this phase, the landing order is locked.

### Modifying landing sequence

Landing order can be modified by dragging a label in the AMAN user interface. The dragged label will stay locked on the timeline where it was placed and will no longer be moved or re-sequenced automatically if ETO changes. To indicate this a filled square symbol (■) will appear next to the label.
