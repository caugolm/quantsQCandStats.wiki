WiP, also

Directly follows getStats() with one added option: statsTermOfInterest. statsTermOfInterest is to be set as one of the rows of output from the summary(lm(formula)) output. So, if you wanted to see regions where AgeAtMRI was significant, following the getStats() wiki page example:

outList <- list() outList <- getStats(df = filteredQuantsData, varOfInterest = "Phenotype", covarOfInterest = "AgeAtMRI", otherCovarString = "", **statsTermOfInterest = "AgeAtMRI"**, lut = labelnames, colorMat = colorPal, sigValue = .05, multipleCorrectionMethod = "none", outFileRoot = "thickness_Normal-bvFTD_Age", sep="_")))

and instead of seeing the significant group ("Phenotype") effects, you'll see the effect of age.

Additionally, it allows for testing of interaction effects. So, if you wanted to look for regions where bvFTD was thinning more with age than controls, instead use:

outList <- list() 
outList <- getStats(df = filteredQuantsData, varOfInterest = "Phenotype", covarOfInterest = "AgeAtMRI", otherCovarString = "", **statsTermOfInterest = "PhenotypebvFTD:AgeAtMRI"**, lut = labelnames, colorMat = colorPal, sigValue = .05, multipleCorrectionMethod = "none", outFileRoot = "thickness_Normal-bvFTD_PhenoAgeInter")))