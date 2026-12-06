# Jingi Min

I study computer science at **UC San Diego**. I like building software that can tell you something about the physical world. A favorite example fits on a chip and gets just 64 temperature readings to work with.

[Portfolio](https://jingimin.dev) · [LinkedIn](https://www.linkedin.com/in/jingimin) · [Email](mailto:j6min@ucsd.edu)

![Anyone home? Frame A is mostly cool with a few slightly warmer pixels. Frame B has a bright cluster just right of center. Both grids use the same 21–29 °C scale.](./assets/anyone-home.svg)

**Which frame would my room sensor mark as occupied?** These are two simulated inputs for the model I run on an ESP32. Each square stands for one pixel of an 8×8 thermal sensor.

<details>
<summary><strong>Reveal the model’s answer</strong></summary>

**Frame B.** The published model scores A at **0.09** and B at **0.91**. The firmware reports a person present when the score exceeds **0.50**.

One detail I like is that the firmware measures the largest connected patch of warm pixels. That gives the model a way to distinguish a single hot spot from warmth spread across neighboring pixels.

[Watch the detector in action](https://www.youtube.com/shorts/rcsbw_iNzZQ) · [Read the firmware](https://github.com/jjingi/thermal-presence-detector/blob/d0af28acfcbb5f5d1d34e55868757729eef91c71/esp32/src/main.cpp#L69-L216)

</details>

## Pick a project to explore

| If you want to… | Start here |
| --- | --- |
| **Explore a coastline** | I aligned satellite, buoy, and water-sample data by week to estimate harmful algal bloom risk in California. [Open the map](https://harmful-algal-bloom-predictor.vercel.app/) |
| **Review a merge** | I added Azure Blob Storage to Portabase. The provider polls Azure so a backup job can tell when the copy has finished. [Read PR #328](https://github.com/Portabase/portabase/pull/328) |
| **Look inside a sneaker scanner** | I connected two Raspberry Pis for Pukka so our team could compare shoes using photos, weight, and spectral readings. [Watch our demo](https://youtu.be/BXEAEpVvVXY) |
| **Compare two grocery aisles** | My matcher pairs Walmart products with their Wegmans counterparts and checks whether the package sizes agree. [Inspect the matching pipeline](https://github.com/jjingi/grocery_matching#readme) |

## In the lab

At UC San Diego, I turned interior design magazine material into **4,964 searchable skill cards** for InteriorAgent. The research question I like here is how to give an agent enough design knowledge to furnish a room someone would actually use. [Explore InteriorAgent](https://github.com/KunalMGupta/interioragent)

Away from the lab, I’m into tennis, lifting, and sneakers.
