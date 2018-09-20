Neuropythy has a particular focus on retinotopic mapping and properties of the visual cortex due to its author's interest in visual neuroscience. Most of the functionality relating to retinotopy and retinotopic maps is packaged in the `neuropythy.vision` package. This package contains many tools:

* [Prediction of retinotopic maps, based on sulcal anatomy](#prediction)
* [Bayesian inference of retinotopic maps, given a small amount of measured retinotopy](#inference)
* [Conversion of retinotopy fields between various forms (e.g., cartesian versus polar coordinates)](#conversion)
* [Principled smoothing of retinotopic maps](#smoothing)

## <a name="history"/> A Brief Timeline of Retinotopic Mapping

(Note: this list is a work in progress and not complete.)

| Year | Reference | Description |
|------|-----------|-------------|
| 1909 | Inouye (1909)<sup>1</sup> | In 1909 Tatsuji Inouye, a Japanese ophthalmologist, created the first retinotopic map by studying the relationship between brain injuries and visual field loss. His subjects were soldiers wounded in the Russo-Japanese war of 1904 and 1905. |
| 1918 | Holmes (1918)<sup>2</sup> | In 1918, Gordon Holmes, a British neurologist, independently discovered retinotopic maps using the same method as Tatsuji Inouye. His subjects were British soldiers wounded in World War I. |
| 1994 | [Engel et al., (1994)](https://doi.org/10.1038/369525a0) | Steven Engel and colleagues developed an expanding-ring and rotating-wedge stimulus used to produce high-quality retinotopic maps using non-invasive functional MRI. |
| 2008 | [Dumoulin &amp; Wandell, (2008)](https://doi.org/10.1016/j.neuroimage.2007.09.034) | Serge Dumoulin and Brian Wandell proposed a population receptive field (pRF) model of visual cortex that improves on previous travelling-wave methods of estimating retinotopic map parameters. |
| 2008 | [Hinds et al., (2008)](https://doi.org/10.1016/j.neuroimage.2007.10.033) | Oliver Hinds and colleagues used [FreeSurfer](https://surfer.nmr.mgh.harvard.edu/)'s cortical surface alignment to show that the boundary of V1 was well-predicted by anatomy. See [Dale et al., (1999)](https://doi.org/10.1006/nimg.1998.0395) and [Fischl et al., (1999)](https://doi.org/10.1006/nimg.1998.0396) for details on FreeSurfer's cortical surface alignment. |
| 2012 | [Benson et al., (2012)](https://doi.org/10.1016/j.cub.2012.09.014) | Noah Benson and colleagues built on the work of Hinds et al. by showing that the retinotopic organization of V1, in addition to its boundaries, was in register between subjects after anatomical alignment. |
| 2014 | [Benson et al., (2014)](https://doi.org/10.1371/journal.pcbi.1003538) | Noah Benson and colleagues constructed an anatomically-based retinotopic atlas of V1, V2, and V3--for a subject aligned to FreeSurfer's *fsaverage* atlas, the retinotopic maps in V1-V3 could be predicted using interpolation from this atlas. |
| 2015 | [Wang et al., (2015)](https://doi.org/10.1093/cercor/bhu277) | Liang Wang and colleagues published an atlas of the boundaries of V1, V2, V3, hV4, V3a, V3b, LO1, LO2, VO1, VO2, and a number of other visual areas by aligning the cortical surfaces of 53 subjects using FreeSurfer. |
| 2018 | [Benson &amp; Winawer, (2018)](https://doi.org/10.1101/325597) | Noah Benson and Jonathan Winawer describe a Bayesian method that fits a model of retinotopic maps to the entire visual cortex rather than to individual voxels. | 

---

<sup>1</sup> Inouye T (**1909**) Die Sehstörungen bei Schussverletzungen der kortikalen Sehsphäre nach Beobachtungen an Verwundeten der letzten japanischen Kriege. (Engelmann, Leipzig)

<sup>2</sup> Holmes G (**1918**) Disturbances of vision by cerebral lesions. *Brit. J. Ophthal.* 2:353-384

## <a name="prediction"/> Anatomy-based Prediction of Retinotopic Maps

Prediction of retinotopic maps can be performed using either neuropythy's `neuropythy.vision.predict_retinotopy` function or the `benson14_retinotopy` command. The two methods use the same code but have different interfaces. Both apply the method described by [Benson et al., (2014)](https://doi.org/10.1371/journal.pcbi.1003538), which builds on previous work by [Hinds et al., (2008)](https://doi.org/10.1016/j.neuroimage.2007.10.033). Both of these works used [FreeSurfer](https://surfer.nmr.mgh.harvard.edu/)'s cortical-surface alignment method, in which subjects are aligned to an average atlas called the [*fsaverage*](https://surfer.nmr.mgh.harvard.edu/fswiki/FsAverage). Once two subjects' cortical surfaces are aligned to this atlas, the functional organization of their cortices is also approximately aligned due to an approximate correspondence between anatomical structure and function. Accordingly, good estimates of a subejct's retinotopic maps may be made by aligning their cortices to the *fsaverage* atlas and interpolating the maps from the atlas onto the subject's cortical surfaces.

Both of neuropythy's methods for predicting retinotopy based on anatomy use an updated version of the atlas published by [Benson et al., (2014)](https://doi.org/10.1371/journal.pcbi.1003538). This newer atlas was constructed in a similar fashion as the atlas in the original publication but used a larger dataset and updated minimization algorithms.

### Using `neuropythy.vision.predict_retinotopy`


