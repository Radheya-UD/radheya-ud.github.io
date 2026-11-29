# Hi, I'm Radheya

I'm a Ph.D. student in Quantum Science and Engineering at the University of Delaware. I design tiny photonic devices that help us work with light, one photon at a time. My research focuses on making it easier to generate, guide, and collect photons from erbium ions embedded in gallium arsenide, with quantum networks and electrically pumped single-photon emitters as the longer-term goals.

I enjoy designing photonic devices and characterizing how they behave in the lab. Much of my design work uses inverse design, where I start with what I want light to do and use optimization to find a suitable structure. I like working with fabrication and measurement teams to see how those designs hold up in practice. I'm also interested in quantum optics and using spectroscopy to understand how light interacts with matter.

## Projects

### Grating couplers: getting light off the chip

Light in a waveguide travels along the chip, but our measurement equipment needs a way to collect it. A grating coupler redirects that light out of the plane of the chip. For our single-photon devices, this lets us collect the emitted photons and study their properties, including whether the source emits one photon at a time.

I designed GaAs grating couplers that reached **40% coupling efficiency in simulation, compared with 13% for the conventional design**—roughly three times as efficient. The optimization included limits on how small the features could be, so the designs accounted for fabrication from the start. I also checked how performance changed with wavelength and etch depth to understand how sensitive the couplers were to fabrication variations.

![Inverse-designed grating coupler in a suspended GaAs membrane](/assets/img/ID_coupler.png)

### Nanobeam cavities: keeping light close to an emitter

Getting an emitter to interact strongly with light is easier when the light stays close by. A nanobeam cavity confines light to a small region, giving an embedded emitter more opportunity to interact with it. The aim is to help direct emission into a useful optical mode, so more of those photons can eventually be collected.

I design photonic-crystal nanobeam cavities for erbium-based devices at telecom wavelengths. One simulated result at **1545 nm reached a quality factor of about 8.1 million**, while confining light to a mode volume of **0.428 (λ/n)³**. Together, these describe a cavity that holds light for a long time in a small space—useful for strengthening its interaction with an emitter. I build fabrication limits into the optimization and work with nanofabrication researchers to keep the designs practical.

![Optimized nanobeam mirror taper showing the hole shapes and spacing across 20 labeled cells.](/assets/img/nanobeam-mirror-taper.png)

*The optimized mirror taper: the hole shapes and spacing vary along the beam to shape how light is confined.*

![Simulated magnitude of the Ey electric-field component along a nanobeam cavity, labeled N=15, baseline.](/assets/img/nanobeam-field-profile.png)

*The simulated electric-field profile shows light concentrated around the center of the cavity. The supplied plot is labeled “N=15, baseline” and shows the magnitude of the Ey component.*

Simulation results at **1545 nm**:

| Quantity | Value |
| --- | --- |
| Quality factor, Q | 8.105070 × 10⁶ |
| Mode volume, V | 0.427733 (λ/n)³ |
| Q/V | 1.894890 × 10⁷ (n/λ)³ |

*Here, λ is the wavelength and n is the refractive index used to normalize the mode volume.*

### Mode converters: helping photons reach the output

Photons emitted inside a photonic-crystal waveguide need a way to reach the grating coupler, where we can collect them for measurement. Along the way, the light has to pass into a nanobeam waveguide. The two waveguides carry light in different spatial patterns, so the connection needs to account for that difference to avoid losing photons.

I start by choosing an index-guided band in the W1 photonic-crystal waveguide that covers our target wavelengths. Using MIT Photonic Bands, I calculate the light's field pattern—the Bloch mode—at several k points along that band. I then normalize the profiles and bring them into Tidy3D, where each wavelength is paired with its corresponding target field.

I optimize one coupler using these multiple wavelength-specific targets, so the same structure couples light into the intended mode at each selected wavelength. The goal is to help photons from quantum emitters move between the photonic-crystal and nanobeam waveguides, then reach the grating coupler for collection.

![Simulated magnetic fields for the same coupler tested at five wavelengths from 929.43 to 965.99 nm; real Hz on the left and magnetic-field magnitude on the right.](/assets/img/mode-converters-by-wavelength.png)

*One coupler, tested at five wavelengths. Each row shows the simulated field for the same optimized structure, targeting the corresponding Bloch-mode profile calculated in MIT Photonic Bands. The left column shows the real part of Hz; the right shows the magnetic-field magnitude.*

### Checking how closely fabricated devices match the design

A good simulation is only part of the story. Once a device is fabricated, we need to know how closely its shape matches the original layout. Small differences can affect how light behaves, especially in structures with very fine features.

I developed a Python workflow that processes scanning electron microscope images, aligns them with the design files, and compares the shapes. Our pattern-transfer fidelity (PTF) score checks both where material should remain and where it should have been removed. The comparison also highlights extra or missing material, giving the fabrication team a practical way to see where a process needs adjustment.

In our paper, all three device types achieved **more than 90% PTF** in a single fabrication run, without device-specific process optimization. These scores measure how closely the fabricated geometry matches the design; they are not measurements of optical efficiency.

![Pattern-transfer fidelity maps for a polarization demultiplexer, grating coupler, and topology-optimized coupler, with extra material in red and missing material in blue.](/assets/img/ptf-figure-5.png)

*White and black show correctly matched material and air; red marks extra material, blue marks missing material, and gray marks excluded areas. Figure 5 from L. H. Mai, R. S. Sarode, et al., [“Versatile Sleeve-and-Bulk Fabrication of Inversely Designed Nanophotonic Structures with High Pattern Transfer Fidelity”](https://arxiv.org/abs/2609.13460v1) (2026), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Extracted from the PDF.*

| Device | Pattern-transfer fidelity |
| --- | --- |
| Shape-optimized polarization demultiplexer | 91.93 ± 0.60% |
| Shape-optimized grating coupler | 90.07 ± 0.60% |
| Topology-optimized coupler | 97.13 ± 1.09% |

*Each value is the mean ± standard deviation across five devices of that type, measured within selected analysis regions (Figure 5 and Sections IV–V of the paper). I am the second author on this work.*

### Understanding the emitters we design around

A cavity needs to work at the wavelengths where the emitters actually produce light. I analyzed photoluminescence data from erbium-doped GaAs samples supplied by our growth and spectroscopy collaborators to understand how widely the emission frequencies were spread.

That information helps set targets for the cavity design and estimate which emitters a cavity could interact with. Alongside this, I model how the emitter, cavity, and waveguide work together, with the practical goal of getting more emitted photons into a useful output.

### Muon detection during solar events

I also enjoy projects that connect a physical measurement with a data question. For this project, I built a muon detector with guidance from Dr. Axani and explored how its measurements related to extreme solar activity.

The data showed a **4% increase in muon rates during events with high proton flux**. I proposed an analysis framework to study that relationship further.

![Muon rate measurements alongside proton flux](/assets/img/muonAndflux.png)

## Experience

### Photonics research · University of Delaware

Since December 2023, I have worked on photonic inverse design, device simulation, and the connection between design and fabrication. My projects bring together optical modeling, Python automation, and collaboration with materials growth, spectroscopy, and nanofabrication teams.

### DevOps Engineer · Birlasoft

*September 2021 – June 2023 · Consultant to Synchrony Bank*

Before moving into quantum research, I worked on production banking systems. I carried out more than 50 software deployments and helped manage over 200 production and non-production servers. The work involved coordinating development, database, and client teams, as well as planning Linux patching and maintenance. It taught me to approach technical work with reliability and clear communication in mind.

## Tools I work with

- **Design and simulation:** Tidy3D, SPINS-B, Maxwell-B, Legume, and MIT Photonic Bands.
- **Programming and analysis:** Python, NumPy, SciPy, Pandas, and C/C++.
- **Layout and fabrication analysis:** KLayout, GDSII layouts, and scanning electron microscope image analysis.

## Education

- **Ph.D., Quantum Science and Engineering** · University of Delaware · June 2025–present
- **M.S., Quantum Science and Engineering** · University of Delaware · August 2023–May 2025
- **B.E., Computer Engineering** · University of Pune · July 2017–July 2021

## Research writing

L. H. Mai, R. S. Sarode, et al., [“Versatile Sleeve-and-Bulk Fabrication of Inversely Designed Nanophotonic Structures with High Pattern Transfer Fidelity.”](https://arxiv.org/abs/2609.13460v1) arXiv:2609.13460v1, September 2026.

## Talks, posters, and learning

<div class="poster-section" markdown="1">
<div class="poster-section__text" markdown="1">

- Presented the poster “Inverse Design Nanophotonics for Solid-State Spin-Photon Interfaces” at the APS Mid-Atlantic Section meeting, November 2026.
- Research talks at the University of Virginia: Physics Seminar and Materials Science class, September 2026.
- Poster on fabrication-robust inverse-designed couplers at Bryn Mawr Quantum Day, September 2025.
- Poster on inverse-design nanophotonics at the PhotonicsNJ Member Event, July 2025.
- Single Photon Short Course at CU Boulder, August 2025; C2QA Quantum Error Mitigation program, August 2024; Caltech Quantum Engineering Workshop, May 2024.

</div>
<figure class="poster-section__photo">
  <a href="/assets/img/aps-mid-atlantic-poster-2026.jpg">
    <img src="/assets/img/aps-mid-atlantic-poster-2026.jpg" alt="Radheya beside his nanophotonics poster at the APS Mid-Atlantic Section meeting in November 2026" loading="lazy" width="4898" height="4454">
  </a>
  <figcaption>Presenting my poster at the APS Mid-Atlantic Section meeting, November 2026.</figcaption>
</figure>
</div>
