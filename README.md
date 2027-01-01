# Q3 NMOS Controller

**Route individual signals or switch a device’s video, audio and ancillary data together.** The matrix uses NMOS IS-04 to discover endpoints and IS-05 to change connections.

> **Live control** — Keep the padlock closed while inspecting a system. Unlocking enables changes to real devices. Start on an isolated lab system.

[![Explore a simulated 20-device matrix with 60 senders and 60 receivers. Magenta ticks show routes. BCP-008 indicators show endpoint health independently.](screenshots/routing.png)](screenshots/routing.png)

*Explore a simulated 20-device matrix with 60 senders and 60 receivers. Magenta ticks show routes. BCP-008 indicators show endpoint health independently.*

*Simulated lab example.*

## Key features

- Switch video, audio and ancillary data together using natural grouping hints, or expand a device to route individual flows.
- Follow IS-04 inventory changes over WebSockets and filter the routing matrix by sender or receiver.
- Inspect routes with the padlock closed. Unlock to preview changes with Set + Take or enable immediate switching.
- Compare the SDP held by a receiver with its sender’s current SDP. Highlight differences between live descriptions, files or pasted text.
- Check active and staged IS-05 settings side by side. A separate editing lock protects changes to addresses, ports and RTP settings.
- Investigate a failed route down to the individual request and device response, then retry just the affected flow.
- Monitor **BCP-008 sender and receiver status** over IS-12. Double-click a warning to inspect the affected domains and counters.

## Make a first route

1. Open **Settings** and select discovery or enter the registry URL. For a local [Registry](https://github.com/Q3Media/Q3-NMOS-Registry), use the address shown on its status panel.
2. Check the registry address and endpoint labels. Choose one video sender and one video receiver.
3. Unlock the matrix in **Set + Take** mode. Select the crosspoint. Orange indicates a pending change. Press **Escape** to practise cancelling it.
4. Select it again and choose **Take**. Lock the matrix and check the receiver’s declared state.

## Before switching a whole device

Check **Device Details** for the grouping hints and assignments. A source with a single audio flow might feed a device with four audio receivers. Taking a group can disconnect unmatched receivers. Choose individual crosspoints if those inputs must remain unchanged.

| Question | Where to look |
| --- | --- |
| Why were these audio channels grouped this way? | Device Details, including original group hints |
| Which multicast addresses are in use? | Transport |
| What differs between two video streams? | Compare SDPs, including format parameters and clock references |
| Why did this registry win discovery? | Discovery Decisions and the DNS tools |

A declared connection tells you what the endpoint reports. Use [Virtual Receiver](https://github.com/Q3Media/Q3-NMOS-Virtual-Receiver) to examine a lab activation or investigate packet arrival separately.

## Explore the tools

These examples use simulated data. Select an image to inspect it at full resolution.

**BCP-008 status monitoring** uses IS-12 separately from routing. In Dummy Sender or Virtual Receiver, enable **Tools → BCP-008 Status Simulation** and restart the simulated device. Activate the route and choose a fault. In Controller, select **Always show** and double-click a status indicator. The simulation changes reported state without interrupting a physical network path.

<details>
<summary>Dark routing view with simulated BCP-008 health indicators. A receiver can report trouble even while its route is active.</summary>

[![Dark routing view with simulated BCP-008 health indicators. A receiver can report trouble even while its route is active.](screenshots/dark-routing.png)](screenshots/dark-routing.png)

</details>

[![Inspect a simulated BCP-008 synchronisation warning after a PTP reference change. Link, connection and stream status remain healthy.](screenshots/bcp-008-monitor.png)](screenshots/bcp-008-monitor.png)

*Inspect a simulated BCP-008 synchronisation warning after a PTP reference change. Link, connection and stream status remain healthy.*

<details>
<summary>Compare two video SDPs. The interlace flag distinguishes 1080i50 from 1080p25 despite the same frame rate.</summary>

[![Compare two video SDPs. The interlace flag distinguishes 1080i50 from 1080p25 despite the same frame rate.](screenshots/compare-sdps.png)](screenshots/compare-sdps.png)

</details>

<details>
<summary>Read a sender’s SDP with colour-coded media sections and optional line-by-line explanations.</summary>

[![Read a sender’s SDP with colour-coded media sections and optional line-by-line explanations.](screenshots/sdp-inspector.png)](screenshots/sdp-inspector.png)

</details>

<details>
<summary>Inspect active transport parameters and group hints across video, four audio flows and ancillary data.</summary>

[![Inspect active transport parameters and group hints across video, four audio flows and ancillary data.](screenshots/sender-details.png)](screenshots/sender-details.png)

</details>

<details>
<summary>Compare active receiver transport settings with the roles assigned to each input.</summary>

[![Compare active receiver transport settings with the roles assigned to each input.](screenshots/receiver-details.png)](screenshots/receiver-details.png)

</details>

<details>
<summary>Built-in guidance covers routing, transport, discovery and troubleshooting.</summary>

[![Built-in guidance covers routing, transport, discovery and troubleshooting.](screenshots/guidance.png)](screenshots/guidance.png)

</details>

<details>
<summary>Field example from a multi-vendor installation</summary>

[![Site preview supplied by Q3 Media. Device names and addresses reflect the lab at the time of capture.](screenshots/site-preview.png)](screenshots/site-preview.png)

*Site preview supplied by Q3 Media. Device names and addresses reflect the lab at the time of capture.*

</details>

## Portable Windows package

[View releases](https://github.com/Q3Media/Q3-NMOS-Controller/releases) · [Explore the Q3 tools](https://github.com/Q3Media)

When a release is available, choose the application ZIP under **Assets**. Extract the entire archive into a writable folder and keep the accompanying files together. GitHub’s automatic source archives contain this repository’s documentation.

Free to use, including in commercial work and training. Share the complete package unchanged. Keep all branding, credits and licence notices intact. The terms included with the application apply.

Created by Ed Calverley · [Q3 Media Training](https://q3mediatraining.co.uk/) · Q3 Media Ltd
