# Hi, I’m Jingi Min 👋

I study computer science at **UC San Diego** and build backend systems and applied ML tools. My sneaker hobby made its way into the lab, where my team built a scanner to help spot counterfeits.

[Portfolio](https://jingimin.dev) · [LinkedIn](https://www.linkedin.com/in/jingimin) · [Email me](mailto:j6min@ucsd.edu)

## Two things I’ve built

<a href="https://github.com/Portabase/portabase/pull/328"><img src="https://github.com/user-attachments/assets/e42cf057-8f41-46b3-9832-5ff8b7b9b088" width="47%" alt="View my Portabase pull request. The Add Storage Channel screen now includes Azure Blob Storage."></a> <a href="https://youtu.be/BXEAEpVvVXY"><img src="https://raw.githubusercontent.com/tgloyer/Pukka/68968af8ac26611136f3b76e09f9358f6bad1703/hero_scan.png" width="47%" alt="Watch the Pukka demo. A black-and-white sneaker sits inside our illuminated scanner."></a>

### Portabase · When is a backup ready?

I added Azure Blob Storage to Portabase so users can send database backups to Azure from the same screen they use for S3 and Google Drive. Azure can accept a copy request while the bytes are still moving, so my provider waits for the copy to finish before it reports success. [Merged PR #328](https://github.com/Portabase/portabase/pull/328) · [Read the implementation](https://github.com/Portabase/portabase/pull/328/files)

### Pukka · Can you spot a counterfeit sneaker?

Our team built a scanner that compares a sneaker’s photos, weight, and spectral readings. I connected the two Raspberry Pis so our iOS app could use all three signals in one scan. The prototype took **second place** at UCSD’s Art of Product Engineering Demo Day. [Watch the demo](https://youtu.be/BXEAEpVvVXY) · [Explore the scanner code](https://github.com/tgloyer/Pukka/tree/main/pi)

## More projects

<img src="./assets/icons/thermal.svg" width="22" height="22" alt=""> **Thermal Presence**<br>
Can 64 temperature readings tell you if someone’s in a room? My **6.5 KB** model makes that call on an ESP32 using an 8×8 thermal sensor. [Watch it work](https://www.youtube.com/shorts/rcsbw_iNzZQ) · [Code](https://github.com/jjingi/thermal-presence-detector)

<img src="./assets/icons/basket.svg" width="22" height="22" alt=""> **Grocery Matching**<br>
A 5-pack and a 10-pack of Little Bites look almost identical in a product catalog. My Walmart–Wegmans matcher checks pack count before declaring an exact match. [See sample matches](https://github.com/jjingi/grocery_matching/blob/main/matches.csv) · [Code](https://github.com/jjingi/grocery_matching)

<img src="./assets/icons/coast.svg" width="22" height="22" alt=""> **California Bloom Predictor**<br>
Satellites, buoys, and water samples report on different days. I built the pipeline that aligns them by week to estimate harmful algal bloom risk along the California coast. [Explore the map](https://harmful-algal-bloom-predictor.vercel.app/) · [Code](https://github.com/katiemoc/Harmful-Algal-Bloom-Predictor)

**TravelAGNTCY**<br>
If you ask for a flight, the hotel agent can sit that one out. I worked on the agents that route trip requests to the right searches. Our team won the SanD Hacks AGNTCY track. [Watch the demo](https://www.youtube.com/watch?v=T0EkJ9J_IQU&t=86s) · [Hackathon write-up](https://devpost.com/software/travel-agyntc) · [Code](https://github.com/AdityaJadhav17/Travel-Agntcy)

## Beyond these repos

- **HOA Simplified** · I changed our CRM to fetch full emails only when someone opens them. Loading previews first cut estimated Gmail API quota use per profile view by **83%**.
- **Research at UC San Diego** · I turned interior design magazine content into **4,964 searchable skill cards** for InteriorAgent. I also taught an agent six DaVinci Resolve workflows, including how an editor checks the result.
- **ACM at UC San Diego** · I mentored seven students building a handwriting-to-LaTeX tool. We found that taller input images helped the model tell similar math symbols apart.
- **Break Through Tech × WebMD** · I worked on predicting ad spend using only information available before a campaign launches.

<details>
<summary><strong>Languages and tools I use</strong></summary>

**Languages**<br>
<img src="./assets/stack/python.svg" width="18" height="18" alt="">&nbsp;Python ・ <img src="./assets/stack/typescript.svg" width="18" height="18" alt="">&nbsp;TypeScript ・ <img src="./assets/stack/cplusplus.svg" width="18" height="18" alt="">&nbsp;C++ ・ <img src="./assets/stack/sql.svg" width="18" height="18" alt="">&nbsp;SQL

**Backend**<br>
<img src="./assets/stack/fastapi.svg" width="18" height="18" alt="">&nbsp;FastAPI ・ <img src="./assets/stack/postgresql.svg" width="18" height="18" alt="">&nbsp;PostgreSQL ・ <img src="./assets/stack/docker.svg" width="18" height="18" alt="">&nbsp;Docker

**Machine learning**<br>
<img src="./assets/stack/pytorch.svg" width="18" height="18" alt="">&nbsp;PyTorch ・ <img src="./assets/stack/scikitlearn.svg" width="18" height="18" alt="">&nbsp;scikit-learn ・ <img src="./assets/stack/tensorflow.svg" width="18" height="18" alt="">&nbsp;TensorFlow&nbsp;Lite&nbsp;Micro

</details>

Outside of code, you’ll usually find me playing tennis, lifting, or checking out sneakers.
