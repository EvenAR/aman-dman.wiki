# WIP

<img width="633" height="240" alt="image" src="https://github.com/user-attachments/assets/c055a6ca-2a0c-443b-9a03-5653ec496b0f" />

<img width="816" height="800" alt="image" src="https://github.com/user-attachments/assets/050e013f-cc90-46df-aa4c-6f2a1b3bc66a" />

## Important concepts (to be implemented)

### Feeder fix

A feeder fix is a metering point of interest. STAR starting points are typically used as feeder fixes. ACC monitors these and will, when required, get time advisories and consider fixing these before handing traffic over to APP.

### Sequencing horizon

Aircraft are shown on the time scale based on the feeder fix or runway threshold STO (Scheduled Time Over). Ideally the STO is identical to the ETO (Estimated Time Over), but will be adjusted if needed to achieve sufficient spacing on final. When STO and ETO differs significantly, a time advisory will be shown to the controller (TTL - time-to-lose or TTG - time-to-gain).

In the sequencing horizon the landing order is still uncertain and the sequence is frequently updated by comparing the ETO for each aircraft.

#### Direct routings

When aircraft has been given a direct routing to a fix beyond the feeder fix (e.g. IAF or IF), the following will apply:
- Feeder fix timelines: 
  - label will be moved from STO at feeder fix, to _ETO abeam_ feeder fix. 
  - TTL/TTG will be hidden since aircraft is no longer planned to pass feeder fix at STO, but ETO.
- Runway threshold timelines: 
  - label will remain at runway threshold STO. 
  - TTL/TTG will still be there.
- Line connecting the label to the time scale:
  - A triangle will appear pointing towards the label (▶)
- Calculation: ground speed will be used instead of performance data to calculate ETO.

### Locked/frozen horizon

In a point merge system frozen horizon is within the sequencing leg (fan). At ENGM this is around 19 NM from the merge point (IAF). When aircraft reaches this phase, the landing order is decided.



