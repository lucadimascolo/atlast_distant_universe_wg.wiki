# Key use cases within the Galaxies topic: 
   
### Redshift survey (submm SDSS):
* targets: C+ and CO,
* specification: 50-100 km/s resolution, fast survey mode, RMS ~ 10uJy, multiplexing, large bandwidth (>8GHz), flux calibration at 1-3

#### What still needs to be defined
* comparison with upcoming facilities in optical/NIR
* where is the 10 uJy sensitivity requirement coming from? 
* redshift range? (only says z>1)
* details of line strengths across redshift range
* main science objectives from such a redshift survey

#### Notes:

This seems like a good "umbrella" case for several other more specific science cases. A redshift survey in and of itself is not a key science objective; we need to define the specific science questions that it could answer and use those to constrain the requirements.

<details>
<summary>Details</summary>

The Sloan Digital Sky Survey (SDSS) has demonstrated the power of a large imaging survey coupled with a dedicated spectroscopic component; over nearly two decades it has enabled a remarkably diverse range of science and has a continuing legacy with on-going projects. We argue that a `sub-mm SDSS' using a 50-m-class single-dish sub-mm telescope would be a similarly powerful and unique tool for galaxy evolution and fundamental cosmology studies. Accessing the sub-mm sky is essential for two reasons: (i) probing rest-frame frequencies close to the peak of the thermal dust emission to obtain accurate estimates of the total $L_{IR}$ and dust temperature; and (ii) targeting the key diagnostic FIR lines across all redshifts, from the peak epoch of galaxy formation at $z\approx1$--2 to earlier times (e.g., [CII] is observed at 474 $\mu$ m at $z=2$). We envision a simple, but highly versatile large-area blind imaging and spectroscopic survey with strong legacy value in and of itself and with a high degree of complementarity to existing and future projects such as Large Synoptic Survey Telescope (LSST), Euclid, WFIRST, SPHEREx, Athena and Square Kilometer Array (SKA) surveys.


</details>

***

### Cold gas/dust content

#### Targets & specification:
* [1] C+ and O++ in the EoR (luminosity function, power spectrum, and kinematics -- meaning, requiring the IFU?)
* [2] dust SED (at least three bands, high-frequency bands needed to constrain Tdust at +/- 5K)
* specification :
* [1] large field of view, nu > 163 GHz, rms ~ 0.1 mJy/beam (over 100-300 km/s, aiming for Mstar ~ 1e9.5 Msun  at z=6-10, flux calibration at 5-10 %
* [2] large field of view, nu > 163 GHz, rms ~ 0.02 mJy/beam for Band 6 (for LIR ~ 3e11 Msun, or Mstar ~ 1e10 Msun at z=2-8)

#### what needs to be defined/understood :
* [1] comparison with current constraints that could be obtained from ALMA, requiring angular resolution is 3"-9" but then kinematics cannot be done?
* [2] single dish constraints from Herschel, JCMT, and what can be improved by having more

<details>
<summary>Details</summary>

</details>


***

### Absorbers

#### Targets & specifications
* targets: molecular/atomic absorbers as a probe of CGM?
* specification : high resolution spectroscopy  (~1 km/s), wide band, multiplexing

#### What needs to be defined
* required sensitivity to detect
* targeting redshift range
* what kind of absorbers?

<details>
<summary>Details</summary>

The baseline design of the survey is to first conduct a multi-band continuum survey over 1000 square degrees in order to uncover over 1-10 million submillimeter sources. These sources will be used as the parent sample where we draw about 0.1-1 million of the brightest and the most compact for follow-up spectroscopic observations, ideally with multi-object spectrograph that has a spectral resolution of 105-106 and covers as wide of a spectral range as possible.

With a multi-object spectrograph that offers sufficiently high spectral resolution, we plan to first conduct a uniform search of molecular absorbers, which allows us to construct molecular hydrogen column density function. Like the SDSS, the AtLAST survey that covers a wide spectral range will also allow us to achieve a number of science goals, including detection of a school of molecular species in absorption, including isotopes which are very challenging to be detected in emission, which allows  comparison of the isotope ratios from local galaxies up to high redshifts. In addition, using molecular lines with multiple transitions in absorption a percent level estimate of the Cosmic Microwave Background (CMB) temperature can be derived. Perhaps most importantly, by directly measuring the abundances on species such as neutral Carbon and CO, it is possible to constrain the abundance ratios of both species to molecular hydrogen, which are one of the major uncertainties in emission line studies when converting the observed intensity to gas masses (e.g., the $\alpha_{CO}$ conversion factor).

</details>

***

### Circumgalactic medium

- targets : 'cold' CGM; CO(J=1,2,3), [CI], C+, [OI], N+
- specification: sensitivity strictly depends on the target, 4-8 GHz bandwidth for continuum subtraction, ~10-50 km/s, heterodyne/IFU, multiplexing

#### What needs to be defined:
* simulations for high-z?...; 
* how/what kind of the constraints could be connected to a better understanding of galaxy evolution
* required sensitivity?

<details>
<summary>Details</summary>

</details>

***

### AGN
- variability
    - targets: monitoring ~ 200 brightest BCGs at 100 GHz at 2-3 month cadence > 5 years, potentially absorbers, SZ as well
    - specification : 100-230 GHz, normal bandwidth (~16 GHz), 6-15", 0.2 mJy, flux calibration <10%
- absorbers (QSO/AGN sightlines, see above)
- circumgalactic medium (see above)

<details>
<summary>Details</summary>

</details>

***

### Galaxies in cosmological context/cosmology
- **Clustering**
        - targets: CO lines for SMGs..? (only?), main target z\~1-4.5 (but fine-structure lines are also mentioned), down to \~1e9 Msun with SFR\~5 Msun/yr at z\~2
        - specification : requiring B3 & B4, wide band, resolution <50 km/s, resolution <1", multiplexing, 10 uJy/beam (over >100 km/s), 10-50% flux calibration uncertainty?, wide area
        - what needs to be defined: what can be really improved by having a lot more 'environment' constraints
    - line intensity mapping (LIM)
        - targets: C+, CO line intensity mapping
        - specification: > 163 GHz for C+ (1<z<10), lower bands for CO at z<2.8; main redshift range 2<z<8, >300 km/s, IFU (Bryan+16; need to check), wide area
        - what needs to be defined: quantitative LIM expectations, the exact synergies with other telescopes including Euclid, DESI or LSST, CMB experiments,  as well as upcoming facilities including CCAT-prime
    - redshift survey (see above)
    - CGM (see above)

<details>
<summary>Details</summary>

</details>