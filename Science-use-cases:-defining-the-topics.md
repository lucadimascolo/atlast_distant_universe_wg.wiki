Suggested divisions of science cases:

[Galaxies](https://github.com/jtr6/atlast_distant_universe_wg/wiki/Galaxies)

Clusters



Here is a list of the science use cases from the initial call:

* A redshift survey of the early Universe

* Cold gas in the Epoch of Reionization

* Searching and characterizing the molecular absorbers in the Universe

* SMG environment & clustering

* Dust in star-forming galaxies

* Variability of accretion onto the most massive black holes

* Line intensity mapping survey

* Bringing light to elusive galaxy clusters

* Resolved rSZ temperature profiles

* The hidden circumgalactic medium of galaxies


#suggestion of the subgroups and summaries

In-depth analysis of:
- Why the science goals are important
- What the detailed requirements are to meet those goals
- What compromises are acceptable, and conversely, not acceptable
- How long such observations will take, using the sensitivity calculator when available
- What types of generalized instruments are required


-- in the following, "what needs to be defined" is Minju's personal opinion for now, so freely edit or add more

- Galaxies
    - redshift survey (submm SDSS):
        - targets: C+ and CO,
        - specification: 50-100 km/s resolution, fast survey mode, RMS ~ 10uJy, multiplexing, large bandwidth (>8GHz), flux calibration at 1-3 %
        - what needs to be defined: comparison with upcoming facilities in optical/NIR, where is the 10 uJy coming from? redshift range? (only says z>1)

    - cold gas/dust content
        - targets :
            - [1] C+ and O++ in the EoR (luminosity function, power spectrum, and kinematics -- meaning, requiring the IFU?)
            - [2] dust SED (at least three bands, high-frequency bands needed to constrain Tdust at +/- 5K)

        - specification :
            - [1] large field of view, nu > 163 GHz, rms ~ 0.1 mJy/beam (over 100-300 km/s, aiming for Mstar ~ 1e9.5 Msun  at z=6-10, flux calibration at 5-10 %
            - [2] large field of view, nu > 163 GHz, rms ~ 0.02 mJy/beam for Band 6 (for LIR ~ 3e11 Msun, or Mstar ~ 1e10 Msun at z=2-8)
        - what needs to be defined/understood :
            - [1] comparison with current constraints that could be obtained from ALMA, requiring angular resolution is 3"-9" but then kinematics cannot be done?
            - [2] single dish constraints from Herschel, JCMT, and what can be improved by having more

    - absorbers
        - targets: molecular/atomic absorbers as a probe of CGM?
        - specification : high resolution spectroscopy  (~1 km/s), wide band, multiplexing
        - what needs to be defined: required sensitivity to detect, targeting redshift range, what kind of absorbers?

    - circumgalactic medium
        - targets : 'cold' CGM; CO(J=1,2,3), [CI], C+, [OI], N+
        - specification: sensitivity strictly depends on the target, 4-8 GHz bandwidth for continuum subtraction, ~10-50 km/s, heterodyne/IFU, multiplexing
        - what needs to be defined: simulations for high-z?...; how/what kind of the constraints could be connected to a better understanding of galaxy evolution, and sensitivity?


- AGN
    - variability
        - targets: monitoring ~ 200 brightest BCGs at 100 GHz at 2-3 month cadence > 5 years, potentially absorbers, SZ as well
        - specification : 100-230 GHz, normal bandwidth (~16 GHz), 6-15", 0.2 mJy, flux calibration <10%
    - absorbers (QSO/AGN sightlines, see above)
    - circumgalactic medium (see above)

- Clusters
    - ICM/resolved SZ
        - targets: thermodynamic properties, diffuse emission
        - specification: wide field of view, multi-band imaging, 10-20 arcsec (but smaller the better), ~ 10uJy/beam at Band 8 (5 keV, 1e15 Msun up to z~1.5)
        - what needs to be defined: simulations regarding feasibility (to constrain rSZ)

- Galaxies in cosmological context/cosmology
    - clustering
        - targets: CO lines for SMGs..? (only?), main target z~1-4.5 (but fine-structure lines are also mentioned), down to ~1e9 Msun with SFR~5 Msun/yr at z~2
        - specification : requiring B3 & B4, wide band, resolution <50 km/s, resolution <1", multiplexing, 10 uJy/beam (over >100 km/s), 10-50% flux calibration uncertainty?, wide area
        - what needs to be defined: what can be really improved by having a lot more 'environment' constraints
    - line intensity mapping (LIM)
        - targets: C+, CO line intensity mapping
        - specification: > 163 GHz for C+ (1<z<10), lower bands for CO at z<2.8; main redshift range 2<z<8, >300 km/s, IFU (Bryan+16; need to check), wide area
        - what needs to be defined: quantitative LIM expectations, the exact synergies with other telescopes including Euclid, DESI or LSST, CMB experiments,  as well as upcoming facilities including CCAT-prime
    - redshift survey (see above)
    - CGM (see above)
