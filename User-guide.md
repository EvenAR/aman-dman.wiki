# TODO

<img width="633" height="240" alt="image" src="https://github.com/user-attachments/assets/c055a6ca-2a0c-443b-9a03-5653ec496b0f" />

<img width="816" height="800" alt="image" src="https://github.com/user-attachments/assets/050e013f-cc90-46df-aa4c-6f2a1b3bc66a" />

## Direct routings (to be implemented)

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

ℹ️ In a point merge system frozen horizon is within the sequencing leg (fan)