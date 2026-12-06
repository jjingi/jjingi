# Jingi Min

![Jingi Min · Software Engineer · Backend systems, automation, and applied ML.](./assets/jingi-min.svg)

I study computer science at UC San Diego and build backend systems and applied ML tools. I like the part where the model meets the real world: deciding when two groceries are actually comparable, or getting a room sensor to work without a camera.

[Portfolio](https://jingimin.dev) · [LinkedIn](https://www.linkedin.com/in/jingimin) · [Email](mailto:j6min@ucsd.edu)

## Things I've built

**[Thermal Presence](https://github.com/jjingi/thermal-presence-detector) · Can a room tell you it’s occupied without filming anyone?**  
I trained a model on readings from an 8×8 thermal sensor and shrank it to **6.5 KB** so it could run on an ESP32. The device sends its prediction over MQTT to a live dashboard. [Watch the demo ↗](https://www.youtube.com/shorts/rcsbw_iNzZQ)

**[BetterBasket](https://github.com/jjingi/grocery_matching) · Is the cheaper grocery actually the same product?**  
A six-pack and a single bottle can have the same total volume. I built separate rules for exact matches and store-brand substitutes, then wrote **88 tests** for cases like that. For substitutes, TF-IDF narrows the search before an LLM reviews the shortlist.

**[Harmful Algal Bloom Predictor](https://github.com/katiemoc/Harmful-Algal-Bloom-Predictor) · Which stretches of the California coast are at risk?**  
I built a weekly pipeline that brings water samples, satellite temperatures, and buoy readings together. I trained a Random Forest on older observations and evaluated it on newer ones. [Explore the live map ↗](https://harmful-algal-bloom-predictor.vercel.app/)

**[Portabase](https://github.com/Portabase/portabase/pull/328) · When is a backup actually ready?**  
I added Azure Blob Storage to this open-source backup tool. Azure can accept a copy before the data finishes moving, so the integration checks that the copy finished before reporting success. [Read the merged PR ↗](https://github.com/Portabase/portabase/pull/328)

## Research, work & mentoring

- **UC San Diego · Undergraduate Research Assistant.** I turned interior design magazine content into **4,964 searchable skill cards** for InteriorAgent. On a related project, I taught a computer-use agent six DaVinci Resolve workflows, including what an editor checks beyond which buttons to press.
- **HOA Simplified · Software Engineering Intern.** I build tools for property managers. One change cut estimated Gmail API quota use per contact profile by **83%**: the CRM loads previews first and only fetches a full email when someone opens it.
- **ACM at UC San Diego · AI Project Mentor.** I mentored seven students building a handwritten-math-to-LaTeX tool. When the model mixed up similar symbols, we tested taller input images; whole-expression accuracy rose from **58.55% to 64.34%** in that comparison.
- **Break Through Tech · AI/ML Fellow.** I worked with WebMD to predict pharmaceutical ad spending before a campaign launches, using only information the team would have at planning time.

## Two team projects worth a look

- **[TravelAGNTCY](https://github.com/AdityaJadhav17/Travel-Agntcy)** — I worked on the agents that coordinate flight, hotel, and activity searches. We won the [SanD Hacks AGNTCY track](https://devpost.com/software/travel-agyntc). [Watch the demo ↗](https://www.youtube.com/watch?v=T0EkJ9J_IQU&t=86s)
- **[Pukka](https://github.com/tgloyer/Pukka)** — My interest in sneakers turned into a two-Raspberry-Pi prototype. I connected the camera, spectral, and weight measurements so an iOS app could request one combined reading. Our team placed second at UCSD’s Art of Product Engineering Demo Day. [Watch the demo ↗](https://youtu.be/BXEAEpVvVXY)

**Tools I reach for:** Python, TypeScript, C++, SQL · FastAPI, PostgreSQL, Docker · PyTorch, scikit-learn, TensorFlow Lite Micro

Away from the keyboard, I’m usually playing tennis, lifting, or looking at sneakers.
