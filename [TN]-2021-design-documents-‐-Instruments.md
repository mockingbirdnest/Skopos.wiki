*Archive of the 2019–2021 design documents from https://github.com/Kerbalism/Skopos/wiki/Design, and earlier from https://github.com/Kerbalism/Kerbalism/wiki/Dev-~-Satellite-Contracts/.*

The structure of this section does *not* mirror that of the [_Orbits and missions_](%5BTN%5D-2021-design-documents-‐-Orbits-and-Missions) one. This is because instruments are similar across very different mission types: Earth observation telescopes and space observatories are [not fundamentally different](https://what-if.xkcd.com/32/), aside from being pointed in different directions; likewise radio is radio, and the same antenna can be used for communications as well as SAR (example: Magellan high gain).

# Imagers

Imaging tasks require, among other things:
- that enough light from the target make it to the sensor;
- that the image have sufficient resolution;
- that the target lie within the field of view (for extended targets, i.e., planetary surfaces or sky surveys, this requirement becomes one of coverage of the target).

The primary characteristics that are relevant to those requirements are aperture and field of view.
Greater aperture grants more light, and a greater maximal resolution; however, a larger aperture directly leads to a bulkier and heavier part.

A narrower field of view allows for higher resolution (within the diffraction limit), but leads to lower coverage of extended targets.

We first split the electromagnetic spectrum in three regions that require a fundamentally different optical train, in such a way that hardware that observes in one region cannot observe far in the others:
- Optical: infrared through ultraviolet, with conventional optics: various classic reflectors, refractors at small apertures, the occasional catadioptric design;
- X-ray & EUV: grazing incidence optics, i.e., [Wolter telescopes](https://en.wikipedia.org/wiki/Wolter_telescope), or normal incidence multilayer coated optics;
- Microwave: the land of antennæ, with feed horns and other radio magic.

Most instruments fall squarely in one category or the other, and spacecraft that need to image across those boundaries carry multiple optical trains: DIRBE (IR) and DMR (microwave) on COBE, OM (visible & UV) and the main telescope (X-ray) on XMM-Newton.

## Optical imagers

Within the optical range, a characteristic that influences mission constraints and repurposability is the set of wavelengths imaged by the instruments. For the sake of simplicity, we can discretize that in a few bands:

- UV;
- Visible;
- NIR;
- MIR;
- FIR.

TODO(egg): define the wavelength ranges; can we get away with just NIR & FIR?

#### Game mechanics for optical imagers

The modeling of the instruments has to be oversimplified. KSP’s part-based approach means that we cannot do anything really in-depth when it comes to instrument design, and the goal here is not to make the player play a game of tweakables.
As a result, the only things that we model are those that materially affect mission design and cross-mission reusability, with a focus on orbit design.

Support for some set of bands can be a VAB tweakable.
The tradeoffs that discourage giving every telescope instruments for FIR to UV are:
- instruments add mass, so you should not bring an instrument that will not be usable;
- IR bands come with thermal constraints;
- supporting few bands makes it possible use mirror coatings that are more performant in those bands (but catastrophic in the others), e.g., Ag for visible, or Au for NIR & MIR, instead of Al.

The FoV should be a VAB tweakable as well; since we are not modelling the effects on weight of silly optics (a 2.4 m fisheye lens would be heavy), we should set a smaller upper limit on large apertures (2′.5 to 12° covers the HST-to-Kepler range), and a larger one for smaller instruments (see the survey below; up to at least 25° at 10 cm to cover TESS, 60° at 5 cm for solar imagers, and all the way to 180° on the tiny MARCI).

What remains is apertures; we need a selection of parts to cover the different apertures, from the webcam-sized MARCI to the HST which is the size of a Rockomax Jumbo-64.

Quoth the raptor:
> <@𒀯 𒄷 𒄈𒀭𒁇> example telescope sizes: 0.1 m (probe), 0.3 m (large probe, small telescope), 0.9 m (Spitzerish), 2.7 m (better HST), ~~5.4 m (smol JWST)~~ 8.1 m (chonk LUVOIR-B)

To that we must add at least a 30 mm camera, and a 10 mm one wouldn’t hurt.
In terms of looks, the 30 cm through 2.7 m ones can look like a classic space telescope (Spitzer, HST, Kepler, etc.), the real life looks of the smaller ones vary, from long cylinders to something more akin to a video camera.
A camera seems like a nice distinct look (since the telescopes already look like cylinders).
The 8.1 m telescope should ideally have a JWSTesque look (at those sizes, you typically don’t have an optical tube assembly).

Scanning instruments look different, have extra mass from the mechanical components; they must have dedicated parts, as they can have a much broader field of view at similar apertures. The range of apertures here is smaller (nobody is going to fly the Mount Palomar Hale Telescope on its mount, and at smaller aperture wide pushbrooms can be constructed with optics), so we can probably get away with only a couple of parts.

We ignore asymmetric fields of views, both from fixed and scanning imagers. The main reason for that is that handling that would require attitude control (including in timewarp), which does not exist in stock (nor in Principia at the moment).
The swath of a cone is similar to that of a cross-track pushbroom, so this is close enough for low-orbit imaging; for high-orbit (e.g., GEO) imaging, spinning the satellite can be used to create a swath, see, e.g. COBE, MSG, etc.
Note that this spin-induced scan can be combined with a scanning instrument for a two-dimensional scan (e.g., SEVIRI on MSG).

We should also model the occultation of solar Lyot coronagraph.  A Lyot coronagraph has a minimum usable distance (and the same coronagraph looks at higher levels of the corona if it is used further away), so modeling that seems interesting for mission constraints. 
A tweakable toggle for Lyot coronagraph seems OK, a slider for its field seems messy; we should probably make the occlusion a fixed fraction of the field, i.e., constant IWA/OWA.

### Formulæ

TODO(egg): maybe we should use spectral quantities, and give formulæ integrated over a band.

Let 𝑑 be the aperture of the instrument ([𝑑] = m).

If the irradiance from the target is 𝐼 ([𝐼] = W/m<sup>2</sup>), the radiant flux from the target to the instrument is
> 𝛷 = 𝐼 π𝑑<sup>2</sup>/4 ([𝛷] = W).

In particular, for a target with an apparent bolometric magnitude 𝑚<sub>Bol</sub>:
> 𝛷 =  10<sup>-𝑚<sub>Bol</sub>/2.5</sup> 𝑓<sub>0</sub> π𝑑<sup>2</sup>/4.

where
> 𝑓<sub>0</sub> = 2,518 021 002 … × 10<sup>-8</sup> W/m<sup>2</sup>

is the zero point of apparent bolometric magnitudes (see [Résolution B2 *Sur la recommandation du "point zéro" des échelles de magnitude bolométrique absolue et apparente* adopted at the XXIXth General Assembly of the IAU in 2015](https://www.iau.org/static/resolutions/IAU2015_French.pdf)).


TODO(egg): Sensitivity as a function of temperature: what energy needs to be transferred to the sensor for the target to be observed? At what powers do we get into « fry the sensor » range ?

If the observation wavelength is 𝜆 ([𝜆] = m), the diffraction limit (highest possible angular resolution) is
> 𝜃 = arc sin 1.22 𝜆 / 𝑑 ([𝜃] = rad).

Note that, outside of radio which is treated separately, 𝜆 ≪ 𝑑, so 𝜃 = 1.22 𝜆 / 𝑑 is usable for all practical purposes.
In particular, when observing a planetary surface from a distance ℎ ([ℎ] = m), the best achievable spatial resolution is
> 1.22 ℎ 𝜆 / 𝑑.

TODO(egg): FoV and resolution: we should probably not model sensor characteristics, but for the sake of sanity in computing thresholds we should probably use some fixed reference sensor

### Survey of optical imagers

#### Fixed

<!-- Please keep this list sorted by increasing aperture -->
| Telescope| Aperture | FoV | Bands |
|---|---|---|---|
| [MARCI / MRO](https://mars.nasa.gov/mro/mission/instruments/marci/) | < 1 mm | 180° | Visible, UV |
| [JCM / Juno](https://www.missionjuno.swri.edu/pub/e/downloads/JunoCam_Junos_Outreach_Camera.pdf) | ~3.5 mm (11 mm focal T/3.2) | 58° | NIR, Visible |
| [Mariner 6 & 7 WAC](https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19700009038.pdf) | 10 mm | 11° x 14° | Visible (red/green/blue) |
| [Mariner 9 VIS (WAC)](https://sci-hub.tw/https://doi.org/10.1364/AO.12.001775) | 13 mm | 13°.47 x 10°.45 | ~Visible |
| [Mariner 10 (WAC)](https://sci-hub.tw/https://agupubs.onlinelibrary.wiley.com/doi/abs/10.1029/JB080i017p02357) | 13 mm? (50 mm fl) | 11° x 14° | ~Visible |
| [HI1 / SECCHI / STEREO](https://earth.esa.int/web/eoportal/satellite-missions/s/stereo)* | 16 mm | ~19° (12 to 84 solar radii) | Visible |
| [HI2 / SECCHI / STEREO](https://earth.esa.int/web/eoportal/satellite-missions/s/stereo)* | 21 mm | ~60° (66 to 318 solar radii) | Visible |
| [Cor2 / SECCHI / STEREO](https://earth.esa.int/web/eoportal/satellite-missions/s/stereo)* | 30.5 mm | ~8° (15 solar radii - occultation at 1.25) | Visible |
| [Cor1 / SECCHI / STEREO](https://earth.esa.int/web/eoportal/satellite-missions/s/stereo)* | 36 mm | ~2°.1 (4 solar radii - occultation at 2) | Visible |
| [WISPR inner/ PSP](https://en.wikipedia.org/wiki/WISPR) | 42 mm | 40° | Visible |
| [WISPR outer / PSP](https://en.wikipedia.org/wiki/WISPR) | 51 mm |  58° | Visible |
| [Voyager ISS (wide angle camera)](https://sci-hub.tw/10.1117/12.7972560) | 57 mm? | 3°.2 | ~Visible (some NUV) |
| [Mariner 4 Television Experiment](http://hdl.handle.net/2060/19680019996) | 60 mm | 1°.05 x 1°.05 | Visible (red/green) |
| [TESS](https://en.wikipedia.org/wiki/Transiting_Exoplanet_Survey_Satellite) individual camera | [10.5 cm](https://heasarc.gsfc.nasa.gov/docs/tess/the-tess-space-telescope.html) | 24° | NIR |
| [CTX / MRO](https://mars.nasa.gov/mro/mission/instruments/ctx/) | 10.8 cm | 6° | Visible |
| [Voyager ISS (narrow angle camera)](https://sci-hub.tw/10.1117/12.957423) | 177 mm? | 0°.4 | ~Visible (some NUV) |
| [Mariner 10 (NAC)](https://sci-hub.tw/https://doi.org/10.1117/12.953923) | 178 mm | 0°.36 x 0°.48 | ~Visible |
| [Mariner 6 & 7 NAC](https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19700009038.pdf) | 203.2 mm | 1°.1 x 1°.4 | Visible (green) |
| [LoRRI / NH](https://en.wikipedia.org/wiki/Long_Range_Reconnaissance_Imager) | 20.8 cm | 0°.29 | Visible |
| [Mariner 9 VIS (NAC)](https://sci-hub.tw/https://doi.org/10.1364/AO.12.001775) | 213 mm | 1°.41 x 1°.09 | ~Visible (green) |
| CoRoT | [27 cm](https://arxiv.org/pdf/2005.14155.pdf) | [2°.8](http://www.esa.int/Science_Exploration/Space_Science/COROT_overview) | Visible |
| [OM / XMM-Newton](https://en.wikipedia.org/wiki/XMM-Newton#Optical_Monitor) | 30 cm | 17′ | Visible, UV |
| [EPIC / DSCOVR](https://en.wikipedia.org/wiki/Deep_Space_Climate_Observatory#EPIC) | 30.5 cm | 0°.61 | Visible |
| WISE | 40 cm | 47′ | MIR, NIR |
| [HiRISE / MRO](https://www.uahirise.org/specs/) | 50 cm | 1°.14 | NIR, Visible |
| GALEX | 50 cm | 1°.2 | UV |
| IRAS | 57 cm | [~5′](https://irsa.ipac.caltech.edu/IRASdocs/iras_mission.html) | MIR, FIR |
| [ISO](https://en.wikipedia.org/wiki/Infrared_Space_Observatory) | 60 cm | 3′ per instrument | FIR, MIR, NIR |
| [SST](https://en.wikipedia.org/wiki/Spitzer_Space_Telescope) | 85 cm | ~5′ ([IRAC](https://irsa.ipac.caltech.edu/data/SPITZER/docs/irac/highleveloverview/), [MIPS](https://irsa.ipac.caltech.edu/data/SPITZER/docs/mips/highleveloverview/)) | FIR, MIR, NIR |
| [Kepler](https://en.wikipedia.org/wiki/Kepler_space_telescope) | 95 cm | ~11° (115 deg<sup>2</sup>) | Visible |
| [HST](https://en.wikipedia.org/wiki/Hubble_Space_Telescope) | 2.4 m | [160″ for WFC3 UVIS](https://spacetelescope.org/about/general/instruments/wfc3/) ([complicated](https://hubblesite.org/image/4522/spacecraft)) | NIR, Visible, UV |
| [Herschel](https://en.wikipedia.org/wiki/Herschel_Space_Observatory) | 3.5 m | [~5′](https://www.herschel.caltech.edu/page/instruments) | FIR |
| JWST | 6.5 m | [3′](https://www.cosmos.esa.int/web/jwst-nirspec/home-old) | MIR, NIR |

* For the layout of the STEREO FoVs, see https://stereo.gsfc.nasa.gov/img/secchi_fov_labels.jpg, https://stereo.gsfc.nasa.gov/img/euvi_cor1_2_STEREO_fov_lab.jpg.

#### Scanning 

| Telescope| Aperture | FoV | Bands |
|---|---|---|---|
| [VIIRS / Suomi NPP, NOAA-20](https://en.wikipedia.org/wiki/Visible_Infrared_Imaging_Radiometer_Suite) | 19.1 cm | ~120° | MIR, NIR, Visible |
| [SEVIRI / MSG](https://www.eumetsat.int/website/home/Satellites/CurrentSatellites/Meteosat/MeteosatDesign/index.html) | [50 cm](http://www.esa.int/esapub/bulletin/bullet111/chapter4_bul111.pdf) | 22° | MIR, NIR, Visible |

## X-ray telescopes

| Telescope| Aperture | FoV | Bands |
|---|---|---|---|
| [EUVI / SECCHI / STEREO](https://earth.esa.int/web/eoportal/satellite-missions/s/stereo)* | 98 mm | ~0°.9 (1.7 solar radii) | UV |

TODO: add WFC / ROSAT, EIT / SOHO, ALEXIS, XMM-Newton, CXO

## Imaging radiometers

# Radio

The infrastructure for radar and telecommunications will be primarily based on RA.

In the absence of RA it may be possible to fall back to a degraded version of the telecommunications logic; radar will not be an option in the absence of RA.

Bands must be added beyond what RA already supports (most notably C-band), and it may be necessary to duplicate them for various bandwidths; the default channels are quite narrow, since they are built with DSN comms in mind rather than TV broadcast or synthetic aperture radar.

# Clocks

See _Performance of new GNSS satellite clocks_, http://dx.doi.org/10.5445/KSP/1000036610, table 4.1, for masses and power draws of various clocks.

