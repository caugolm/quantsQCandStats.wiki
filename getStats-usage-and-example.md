WiP, but simple use case presented  

Here I explain how to do an experiment where you compare the mean cortical thickness in each of the Lausanne 125 scale ROIs between groups of controls and patients with bvFTD, using age as a covariate of no interest.

First I'll explain what each argument for the getStats() function is, then I'll present the example use case. Finally, I'll explain the output. 

df = filteredQuantsData is a data frame containing QuANTs output, but is filtered to only include groups you're interested in comparing and one type of "metric" and one type of "measure". Also needs demographic or patient/control info columns if you want to use those in regression

varOfInterest = "Phenotype", where Phenotype is the column in filteredQuantsData you want to analyze (say compare between patients and controls). If you want controls as your reference factor, assign this before running getStats()

covarOfInterest = "AgeAtMRI", (optional) another column in filteredQuantsData that you want to include in the regression

otherCovarString =  "", (optional) a string that gets fed into lm() as an additional independent variable, or variables (eg, "Sex", or "Sex+Education", or "Phenotype:AgeAtMRI")

lut = labelnames, (optional) list of names associated with the label numbers in your filteredQuantsData. If there are more labelnames than label numbers that's fine, but if you have more different labels than labelnames, it'll throw an error and stop

colorMat = colorPal, specify the colors for your varOfInterest. I definitely need to fix this so default is something sensible 

sigValue = .05, two-tailed p-value you want to consider your stats significant at. If you want all regions then use 1

multipleCorrectionMethod = "none", defaults to "none", but feeds this string into p.adjust so you can use anything valid in that function. Uses all labels to deduce correction 

outFileRoot = "thickness_Phenotype_AgeCovar", (optional) file root for saving a txt file with all significant results and a png with a couple of plots to help examine your data

So, with all of that, and example use case: 
allQuantsData <- read.csv("huge/file_with_a_ton_of_data.csv", header=T )
demog <- read.csv("demographic_data_from_INDD_or_wherever.csv")
allQuantsData <- merge(allQuantsData, demog, by.x =c("id","date"), by.y = c("INDDID","MRIDate"))

Just patients of interest
filteredQuantsData <- allQuantsData[allQuantsData$Phenotype %in% c("Normal", "bvFTD"), ]
Just mean thickness 
filteredQuantsData <- filteredQuantsData[filteredQuantsData$measure == "thickness" & filteredQuantsData$metric == "mean", ]
Just lausanne125
filteredQuantsData <- filteredQuantsData[filteredQuantsData$system == "lausanne125",]

numColors <- length(unique(filteredQuantsData$Phenotype ))
getPalette <- colorRampPalette(brewer.pal(9, "Set1"))
colorPal <- getPalette(numColors)
names(colorPal) <- unique(filteredQuantsData$Phenotype ))

labelnames <- read.csv("Lausanne_Scale125.csv")

outList <- list()
outList <- getStats(df = filteredQuantsData, varOfInterest = "Phenotype"", covarOfInterest = "AgeAtMRI", otherCovarString = "", lut = labelnames, colorMat = colorPal, sigValue = .05, multipleCorrectionMethod = "none", outFileRoot = "thickness_Normal-bvFTD_AgeCovar", sep="_")))

outList is a list object with 3 elements: 
  the first is the significant regions (sorted by t-stat)
  the second is the summary(lm(value ~ Phenotype + AgeAtMRI)) output for each label in Lausanne 125
  the third is a (qualitative-use-only, for now at least) plot showing the data for each region in Lausanne 125. 
