# ![Jingi Min — Software engineering and applied ML](./assets/profile-header.svg)

I study computer science at **UC San Diego**. At HOA Simplified, I build communication tools for property managers. In the lab, I help an AI agent use interior design knowledge to plan rooms.

[Portfolio](https://jingimin.dev) · [Résumé](https://jingimin.dev/Jingi-Min-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/jingimin) · [Email](mailto:j6min@ucsd.edu)

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

![Sneaker in a scanner, illustrated in cobalt](./assets/projects/pukka.svg)

### Pukka

**Sneaker authentication**<br>
<code>Python</code> <code>Raspberry Pi</code>

I connected two Raspberry Pis to an iOS app that compares a sneaker’s weight, shape, and spectral readings with an authentic pair. Our team placed **second at UCSD’s Art of Product Engineering Demo Day**.

[Watch the scanner ↗](https://youtu.be/BXEAEpVvVXY) · [Source code](https://github.com/tgloyer/Pukka)

</td>
<td width="50%" valign="top">

![An Earth–Moon trajectory approaching a landing site](./assets/projects/lunar-margin.svg)

### Lunar Margin

**Lunar mission planning**<br>
<code>React</code> <code>TypeScript</code> <code>Cesium</code>

I built the screens for comparing launch dates, costs, and Earth–Moon trajectories. Pick a schedule to see which landing sites near the lunar south pole fit the mission.

[Explore a mission ↗](https://lunar-margin.vercel.app/explore?departure=2027-01-06&arrival=2027-01-10&duration=14&max_slope=none&min_sun=none&min_comm=none&max_dark=24&max_blackout=6&max_roughness=none&run=m-03d5d7c29a&site=SP500_%2B74_-25)

</td>
</tr>
</table>

<img src="./assets/icons/thermal.svg" width="20" height="20" alt=""> **Thermal Presence Detector** · A **6.5 KB** model detects room occupancy on an ESP32 from just 64 temperature readings. [Demo](https://www.youtube.com/shorts/rcsbw_iNzZQ) · [Firmware](https://github.com/jjingi/thermal-presence-detector/tree/main/esp32)

<img src="./assets/icons/coast.svg" width="20" height="20" alt=""> **California Bloom Predictor** · I aligned satellite, buoy, and water-sample data by week to estimate harmful algal bloom risk along the coast. [Live map](https://harmful-algal-bloom-predictor.vercel.app/)

<img src="./assets/icons/basket.svg" width="20" height="20" alt=""> **Grocery Product Matching** · My Walmart–Wegmans matcher found **4,817 candidate pairs**. It checks pack counts even when two packages weigh the same. [Pipeline](https://github.com/jjingi/grocery_matching) · [Sample matches](https://github.com/jjingi/grocery_matching/blob/main/matches.csv)

## Experience

| Period | Role & impact |
| :--- | :--- |
| **Aug 2026**<br>– present | **Software Engineer Intern · HOA Simplified**<br>I cut estimated Gmail API quota use per CRM profile view by **83%** by fetching full messages on demand. I also built a calling dashboard for **21,000 contacts**. |
| **Jun 2026**<br>– Sep 2026 | **AI Project Mentor · ACM at UC San Diego**<br>I mentored seven students building a handwriting-to-LaTeX tool. Increasing input height from 64 to 96 pixels raised exact-match accuracy from **58.55% to 64.34%** in a controlled test. [Try the tool](https://hmer-latex-173461319433.us-west1.run.app/) |
| **May 2026**<br>– present | **AI/ML Fellow · Break Through Tech**<br>For WebMD, I trained a random forest to predict pharmaceutical advertising spend. It reached **R² = 0.673** on a grouped development holdout. |
| **Apr 2026**<br>– present | **Undergraduate Research Assistant · UC San Diego**<br>I turned 181 design-magazine videos into **4,964 searchable records** for an agent that selects furniture, lighting, and materials. [Explore InteriorAgent](https://github.com/KunalMGupta/interioragent) |

## Open source

**Portabase · Azure Blob Storage**<br>
I added Azure as a database backup destination, from the React setup form to the storage provider. The connection test writes and reads a temporary blob so users can check their configuration before the first backup. [Merged PR #328](https://github.com/Portabase/portabase/pull/328) · [Review the changes](https://github.com/Portabase/portabase/pull/328/files)

## Skills

<img src="./assets/stack/typescript.svg" width="22" height="22" alt=""> **Web development**<br>
`TypeScript` · `React` · `Cesium`<br>
Mission schedules, trajectory comparisons, and interactive landing-site maps in Lunar Margin.

<img src="./assets/stack/fastapi.svg" width="22" height="22" alt=""> **Backend & cloud**<br>
`Python` · `FastAPI` · `SQL` · `PostgreSQL` · `Docker` · `Azure Blob Storage`<br>
Streaming thermal readings over WebSockets and backing up databases to Azure in Portabase.

<img src="./assets/stack/scikitlearn.svg" width="22" height="22" alt=""> **Applied ML & data**<br>
`pandas` · `scikit-learn` · `TF-IDF`<br>
Shortlisting comparable grocery products across two stores’ catalogs.

<img src="./assets/stack/cplusplus.svg" width="22" height="22" alt=""> **Embedded systems**<br>
`C++` · `TensorFlow Lite Micro` · `ESP32` · `MQTT`<br>
Running a model on a microcontroller and streaming its occupancy predictions.
