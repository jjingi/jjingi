# Hi, I’m Jingi 👋

I’m a computer science student at **UC San Diego**. I build backend systems and applied ML tools. My projects range from cloud backups to a sneaker-authentication prototype I built with my team.

[Portfolio](https://jingimin.dev) · [LinkedIn](https://www.linkedin.com/in/jingimin) · [Email](mailto:j6min@ucsd.edu)

## Portabase · Open-source contribution

**I added Azure Blob Storage to Portabase**, so users can back up a database to Azure from the same setup screen they use for S3 or Google Drive. [Merged PR #328](https://github.com/Portabase/portabase/pull/328) · [Code changes](https://github.com/Portabase/portabase/pull/328/files)

<a href="https://github.com/Portabase/portabase/pull/328"><img src="https://github.com/user-attachments/assets/e42cf057-8f41-46b3-9832-5ff8b7b9b088" width="340" alt="Portabase’s Add Storage Channel screen, with Azure Blob Storage alongside S3 and Google Drive."></a>

**When is a backup ready?** Azure can accept a copy request while the data is still moving. I made the provider check the copy status before reporting success.

## More builds

<img src="./assets/icons/basket.svg" width="22" height="22" alt=""> **Grocery Matching** · [Sample output](https://github.com/jjingi/grocery_matching/blob/main/matches.csv) · [Code](https://github.com/jjingi/grocery_matching)<br>
Little Bites in a 10-pack and a 5-pack have nearly identical names. My Walmart–Wegmans matcher checks pack count before calling two products an exact match.

<img src="./assets/icons/thermal.svg" width="22" height="22" alt=""> **Thermal Presence** · [Watch demo](https://www.youtube.com/shorts/rcsbw_iNzZQ) · [Code](https://github.com/jjingi/thermal-presence-detector)<br>
I wanted to detect room occupancy without filming anyone. A **6.5 KB** model runs directly on an ESP32 using just 8×8 thermal readings.

<img src="./assets/icons/coast.svg" width="22" height="22" alt=""> **California Bloom Predictor** · [Open live map](https://harmful-algal-bloom-predictor.vercel.app/) · [Code](https://github.com/katiemoc/Harmful-Algal-Bloom-Predictor)<br>
Satellites, buoys, and water samples report on different schedules. I built a pipeline that lines them up by week to estimate bloom risk along the California coast.

**Pukka** · [Watch demo](https://youtu.be/BXEAEpVvVXY) · [Code](https://github.com/tgloyer/Pukka)<br>
I connected two Raspberry Pis so an iOS app could compare sneakers using images, weight, and spectral readings. Our prototype placed second at UCSD’s Art of Product Engineering Demo Day.

**TravelAGNTCY** · [Watch demo](https://www.youtube.com/watch?v=T0EkJ9J_IQU&t=86s) · [Code](https://github.com/AdityaJadhav17/Travel-Agntcy)<br>
A flight-only request shouldn’t trigger a hotel search. I worked on the agents that coordinate just the searches a trip needs. Our team won the [SanD Hacks AGNTCY track](https://devpost.com/software/travel-agyntc).

## Experience

- **Software engineering · HOA Simplified.** I changed our CRM to load email previews first and full messages on demand. That cut estimated Gmail API quota use per profile view by **83%**.
- **Research · UC San Diego.** I turned interior design magazine content into **4,964 searchable skill cards** for InteriorAgent. On a separate project, I taught an agent six DaVinci Resolve workflows, including how an editor checks the result.
- **Mentoring · ACM at UC San Diego.** I guided seven students building a tool that turns handwritten equations into LaTeX. Testing taller input images helped the model distinguish similar symbols.
- **AI/ML fellowship · Break Through Tech.** I worked with WebMD to predict ad spending using only information available before a campaign launches.

## Tech stack

**Languages**<br>
<img src="./assets/stack/python.svg" width="18" height="18" alt="">&nbsp;Python ・ <img src="./assets/stack/typescript.svg" width="18" height="18" alt="">&nbsp;TypeScript ・ <img src="./assets/stack/cplusplus.svg" width="18" height="18" alt="">&nbsp;C++ ・ <img src="./assets/stack/sql.svg" width="18" height="18" alt="">&nbsp;SQL

**Backend**<br>
<img src="./assets/stack/fastapi.svg" width="18" height="18" alt="">&nbsp;FastAPI ・ <img src="./assets/stack/postgresql.svg" width="18" height="18" alt="">&nbsp;PostgreSQL ・ <img src="./assets/stack/docker.svg" width="18" height="18" alt="">&nbsp;Docker

**Machine learning**<br>
<img src="./assets/stack/pytorch.svg" width="18" height="18" alt="">&nbsp;PyTorch ・ <img src="./assets/stack/scikitlearn.svg" width="18" height="18" alt="">&nbsp;scikit-learn ・ <img src="./assets/stack/tensorflow.svg" width="18" height="18" alt="">&nbsp;TensorFlow&nbsp;Lite&nbsp;Micro

Away from the keyboard: tennis, lifting, and sneakers.
