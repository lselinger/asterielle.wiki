# Mission Control

> Derived from the [canonical source](https://github.com/lselinger/asterielle/blob/101016f881bcc9aaef7ca6e310c850949588bc72/docs/user-guide/mission-control.md) at `101016f881bcc9aaef7ca6e310c850949588bc72`.

[Knowledge Base](https://github.com/lselinger/asterielle/wiki/Home) · Alpha.4 guide

## What and why

Plan observing visits against target visibility and the time available at your site. SMART proposes allocations for your review.

## How

1. In Workbench choose **Navigate → Explore Sky**. Search for a target, open its card and choose **Add to Plan**. Repeat for each target. Choose **Mission Control** to open the Planning Desk and review the observing window, site and individual visit goals.
2. Inspect trajectories and availability. Open a visit to edit its settings or allocate a window. Separate visits retain independent goals and settings.
3. Choose **SMART Optimize**. In the proposal compare the current draft with the SMART result, including changes and shortfalls. **Apply Optimization** appears when SMART produces an applicable proposal. Choose it if suitable, or **Cancel** to keep the draft.
4. Choose **Save schedule** and look for the saved confirmation. If needed, undo an applied proposal before saving. In Holodeck, open the intended visit and choose **Observe visit in Holodeck** to review it. If disconnected, choose **Connect Simulator** and wait for **Simulator connected** before explicitly choosing **Image Now**. Entering Holodeck does not connect the simulator automatically. Saving a plan does not start an acquisition. Supervised physical MAGIC is implemented and remains subject to outdoor qualification. Physical project credit requires independently verified exposure evidence.

![A Holodeck planning proposal. The numbered annotations identify the comparison, trajectory and Apply action. Allocated wall time is not accepted integration.](https://github.com/lselinger/asterielle/raw/101016f881bcc9aaef7ca6e310c850949588bc72/docs/images/knowledge-base/smart.png)

*A Holodeck planning proposal. The numbered annotations identify the comparison, trajectory and Apply action. Allocated wall time is not accepted integration.*

For a configured real site, open **Weather outlook** before choosing SMART. Read the cached forecast or consent to fetch a fresh one. **Use only favourable forecast hours for allocation** adds your weather preferences to the geometric constraints. [Review weather, compare nights and recover after a forecast change](https://github.com/lselinger/asterielle/wiki/reference--weather-intelligence).

Use **Make a WISH** or **Plan controls → WISH** to compare photographic intentions before deciding which visits to plan. WISH can follow existing project objectives or keep a simple standalone target across nights. [Set up wishes and compare opportunities](https://github.com/lselinger/asterielle/wiki/reference--wish).

Use **Plan controls → Night Choreographer** to coordinate multiple wishes across evenings and review transitions, unavailable time and changes before transferring a scheduled night here. [Review a coordinated programme](https://github.com/lselinger/asterielle/wiki/reference--night-choreographer).

## What this makes possible

A three-target Holodeck rehearsal allocated 90 minutes of wall time to three visits. Those allocations were opportunities, not 90 minutes of accepted photographic integration. [SMART details](https://github.com/lselinger/asterielle/blob/101016f881bcc9aaef7ca6e310c850949588bc72/docs/smart-optimize.md).
