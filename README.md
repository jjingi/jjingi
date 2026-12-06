# ![Jingi Min — Software engineering and applied ML](./assets/profile-header.svg)

I study computer science at **UC San Diego**. At HOA Simplified, I build communication tools for property managers. In the lab, I help an AI agent use interior design knowledge to plan rooms.

[Portfolio](https://jingimin.dev) · [Résumé](https://jingimin.dev/Jingi-Min-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/jingimin) · [Email](mailto:j6min@ucsd.edu)

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### Pukka

**Sneaker authentication** · Python, Raspberry Pi

I connected two Raspberry Pis over HTTP so our iOS app could compare a sneaker’s weight, shape, and spectral readings against an authentic pair. Our prototype took **second place** at UCSD’s Art of Product Engineering Demo Day.

[Watch the scanner](https://youtu.be/BXEAEpVvVXY) · [Code](https://github.com/tgloyer/Pukka)

</td>
<td width="50%" valign="top">

### Lunar Margin

**Mission planning** · React, TypeScript, Cesium

I built the screens for comparing launch dates, delivery costs, and Earth–Moon trajectories. Pick a schedule in our planner and you can see which landing sites near the lunar south pole fit the mission.

[Explore a mission](https://lunar-margin.vercel.app/explore?departure=2027-01-06&arrival=2027-01-10&duration=14&max_slope=none&min_sun=none&min_comm=none&max_dark=24&max_blackout=6&max_roughness=none&run=m-03d5d7c29a&site=SP500_%2B74_-25)

</td>
</tr>
</table>

- **Thermal Presence Detector** · A **6.5 KB** model runs on an ESP32 and detects room occupancy from an 8×8 grid of temperatures. [Demo](https://www.youtube.com/shorts/rcsbw_iNzZQ) · [Firmware](https://github.com/jjingi/thermal-presence-detector/tree/main/esp32)
- **California Bloom Predictor** · I aligned satellite, buoy, and water-sample data by week to estimate harmful algal bloom risk along the California coast. [Live map](https://harmful-algal-bloom-predictor.vercel.app/)
- **Grocery Product Matching** · My matcher found **4,817 candidate pairs** across Walmart and Wegmans. It checks pack counts to distinguish products that weigh the same but contain different numbers of items. [Matching pipeline](https://github.com/jjingi/grocery_matching) · [Sample output](https://github.com/jjingi/grocery_matching/blob/main/matches.csv)

## Experience

**HOA Simplified · Software Engineer Intern**<br>
*Aug 2026 – present*<br>
I changed the CRM to fetch full emails only when someone opens them, cutting estimated Gmail API quota use per profile view by **83%**. I also built a calling dashboard for **21,000 contacts**.

**UC San Diego · Undergraduate Research Assistant**<br>
*Apr 2026 – present*<br>
I turned 181 design-magazine videos into **4,964 searchable records** that InteriorAgent uses to choose furniture, lighting, and materials. [Explore InteriorAgent](https://github.com/KunalMGupta/interioragent)

**Break Through Tech · AI/ML Fellow**<br>
*May 2026 – present*<br>
For WebMD, I trained a random forest to predict pharmaceutical advertising spend. It reached **R² = 0.673** on a grouped development holdout.

**ACM at UC San Diego · AI Project Mentor**<br>
*Jun – Sep 2026*<br>
I mentored seven students building a handwriting-to-LaTeX tool. In a controlled test, increasing input height from 64 to 96 pixels raised exact-match accuracy from **58.55% to 64.34%**. [Try the tool](https://hmer-latex-173461319433.us-west1.run.app/)

## Open source

**Portabase · Azure Blob Storage**<br>
I added Azure as a database backup destination, from the React setup form to the storage provider. The connection test writes and reads a temporary blob so users can check their configuration before the first backup. [Merged PR #328](https://github.com/Portabase/portabase/pull/328) · [Review the changes](https://github.com/Portabase/portabase/pull/328/files)

## Skills

| Area | Tools I use | Where I’ve used them |
| --- | --- | --- |
| Web development | TypeScript, React, Cesium | Comparing mission schedules and landing sites in Lunar Margin |
| Backend & cloud | Python, FastAPI, SQL, PostgreSQL, Docker, Azure Blob Storage | Serving thermal readings over WebSockets and adding an Azure backup destination to Portabase |
| Applied ML & data | pandas, scikit-learn, TF-IDF | Finding comparable products across two grocery catalogs |
| Embedded systems | C++, TensorFlow Lite Micro, ESP32, MQTT | Running occupancy detection on a microcontroller and streaming its predictions |
