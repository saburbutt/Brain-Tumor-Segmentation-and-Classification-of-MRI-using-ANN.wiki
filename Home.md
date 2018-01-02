# INTRODUCTION

## Introduction to Neuroimaging

![Brain Tumor](https://i.pinimg.com/originals/3e/b7/90/3eb7909d5aa27176108b3352160d272a.jpg)

The standard slice orientation in most brain imaging is trans axial or "axial". Left is shown at right. Note that, like the "lower organs", we look up to the brain. Other standard planes of view are coronal and sagittal.

MRI (magnetic resonance imaging) When protons (here brain protons) are placed in a magnetic field, they become capable of receiving and then transmitting electromagnetic energy. The strength of the transmitted energy is proportional to the number of protons in the tissue. Signal strength is modified by properties of each proton's microenvironment, such as its mobility and the local homogeneity of the magnetic field. MR signal can be "weighted" to accentuate some properties and not others.When an additional magnetic field is superimposed, one which is carefully varied in strength at different points in space, each point in space has a unique radio frequency at which the signal is received and transmitted. This makes constructing an image possible. It represents the spatial encoding of frequency, just like a piano.
1.	When protons are placed in a magnetic field, they oscillate.
2.	The frequency at which they oscillate depends on the strength of the magnetic field.
3.	Protons are capable of absorbing energy if exposed to electromagnetic energy at the 	frequency of oscillation. After they absorb energy, the nuclei release or re-radiate this energy 	so that they return to their initial state of equilibrium. This re-radiation or transmission of 	energy by the nuclei as they return to their initial state is what is observed as the MRI signal.
4.	The return of the nuclei to their equilibrium state does not take place instantaneously, but 	rather takes place over some time.
5.	The return of the nuclei to their initial state is governed by two physical processes:
a.	the relaxation back to equilibrium of the component of the nuclear magnetization which is parallel to the magnetic field, and
b.	the relaxation back to equilibrium of the component of the nuclear magnetization which is perpendicular to the magnetic field.
6.	The time that it takes for these two relaxation processes to take place is roughly equal to:
a.	time T1 for the first process, and
b.	time T2 for the second process.
7.	The strength of the MRI signal depends primarily on three parameters.
a.	 Density of protons in a tissue: The greater the density of protons, the larger the 	signal will be.
b.	T1
c.	T2
8.	The contrast between brain tissues is dependent upon how these 3 parameters differ between 	tissues.
9.	For most "soft" tissues in the body, the proton density is very homogeneous and therefore 	does not contribute in a major way to signal differences seen in image.
10.	However, T1 and T2 can be dramatically different for different soft tissues, and these 	parameters are responsible for the major contrast between soft tissues.
11.	T1 and T2 are strongly influenced by the viscosity or rigidity of a tissue. Generally 	speaking, the greater the viscosity and rigidity, the smaller the value for T1 and T2.
12.	It is possible to manipulate the MR signal by changing the way in which the nuclei are 	initially subjected to electromagnetic energy. This manipulation can change the dependence 	of the observed signal on the three parameters: proton density, T1 and T2. Hence, one has a 	number of different MR imaging techniques ("weightings") to choose from, which 	accentuate some properties and not others.

Normal Tissue
	MR-T1	MR-T2
infarct	dark	bright
bleed	bright	bright
tumor	dark	bright
MS plaque	dark	bright
 
Abnormal Tissue
	MR-T1	MR-T2
dense bone	dark	dark
air	dark	dark
fat	bright	bright
water	dark	bright
 brain	anatomic	interm

Introduction to Tumor Types

The word tumor is a synonym for a word neoplasm which is formed by an abnormal growth of cells. Tumor is something totally different from cancer. A brain tumour is an abnormal growth of the cells inside the brain, which can be cancerous or non cancerous. It is generally caused by abnormal and uncontrolled cell division. Brain tumours are of two types: primary and secondary. Primary brain tumour includes any tumour that starts in the brain.
Primary brain tumours are classified as benign, Pre-Malignant and malignant.
●Benign tumor:
Benign tumours can be removed and the seldom grow back. Benign tumours usually have a border or an edge. They do not spread to other parts of the body
●Pre-Malignant tumor:
Pre-malignant Tumor is a precancerous stage, considered as a disease, if not properly treated it may lead to cancer.
●Malignant tumor:
Malignant brain tumours are generally more serious and often are a threat to life. They grow rapidly in crowd and invade the nearby healthy tissue. Cancer cells may break away from malignant brain tumour and spread to the other parts of the brain or to the spinal cord but it rarely spread to other parts of the body. Any brain tumor is inherently serious and life-threatening because of its invasive and infiltrative character in the limited space of the intracranial cavity. However, its threat level depends on the combination of factors like the type of tumor, its location, its size and its state of development.
According to the World Health Organization and American Brain Tumor Association, the most common grading system uses a scale from grade I to grade IV to classify benign and malignant tumor types. On that scale, benign tumors fall under grade I and II glioma and malignant tumors fall under grade III and IV glioma. The grade I and II glioma are also called low-grade tumor type and possess a slow growth, whereas grade III and IV are called high-grade tumor types and possess a rapid growth of tumors. If the low-grade brain tumor is left untreated, it is likely to develop into a high-grade brain tumor that is a malignant brain tumor. Patients with grade II gliomas require serial monitoring and observations by magnetic resonance imaging (MRI) or computed tomography (CT) scan every 6 to 12 months. Brain tumor might influence any individual at any age, and its impact on the body may not be the same for every individual.
The benign tumors of low-grade I and II glioma are considered to be curative under complete surgical excursion, whereas malignant brain tumors of grade III and IV category can be treated by radiotherapy, chemotherapy, or a combination thereof. The term malignant glioma encompasses both grade III and IV gliomas, which is also referred to as anaplastic astrocytomas. An anaplastic astrocytoma is a mid-grade tumor that demonstrates abnormal or irregular growth and an increased growth index compared to other low-grade tumors. Furthermore, the most malignant form of astrocytoma, which is also the highest grade glioma, is the glioblastoma. The abnormal fast growth of blood vessels and the presence of the necrosis (dead cells) around the tumor are distinguished glioblastoma from all the other grades of the tumor class. Grade IV tumor class that is glioblastoma is always rapidly growing and highly malignant form of tumors as compared to other grades of the tumors. To detect infected tumor tissues from medical imaging modalities, segmentation is employed. Segmentation is necessary and important step in image analysis; it is a process of separating an image into different regions or blocks sharing common and identical properties, such as color, texture, contrast, brightness, boundaries, and gray level.


# PROJECT METHODOLOGY

The image below the shows the complete flow of the steps used in the method. Further details are given in the sub heading of each step.

## Introduction to Project

The given project has the ability to extract statistical gray level co-occurrence matrix features. It can import all sorts of medical images and can run operations like tumor segmentation and can also classify tumours into healthy, unhealthy, LG(low grade glioma) and HG(high grade glioma types) types. It can also extract Region of interest based on user control input and also has the tendency to analyse the images with tools like histogram and mesh plot. All necessary tools for pre-processing are provided in the algorithm developed. All functions are independent of each other. The figure below shows the Mesh plot of an image.

![](https://drive.google.com/file/d/1SCzWtKaJ-EDtcRylu3_HVHvFrTueKTt_/view?usp=sharing)

## Dataset Collection/Preparation
BRATS 2015 dataset for tumors was used for classification of tumor into High grade glioma and Low grade Glioma. First the images were converted from .mha to jpg and a the most suitable slice was selected for tumor representation of the respective category. For testing of Normal MRI images a dataset of MIDAS was taken and the results were verified. T2 weighted images were selected for all purposes.
Preprocessing
For pre processing of images the noise was removed and the image was converted into grayscale. Noise removal was done through k-median method. In Median filtering, the value of an output pixel is determined by the median of the neighbourhood pixels, rather than the mean. The median is much less sensitive than the mean to extreme values (called outliers). Median filtering is therefore better able to remove these outliers without reducing the sharpness of the image. The gray scale conversion function converts RGB images to grayscale by eliminating the hue and saturation information while retaining the luminance. The image below shows the result of preprocessing.

## Skull Stripping and Tumor Extraction
Removal of the skull and other non-brain tissue like dura and eyes from anatomical images, which could otherwise complicate e.g. co-registration and normalization steps. Skull stripping can be part of the tissue segmentation but is mostly done by specialized algorithms that delineate the brain boundary. Skull stripping, also known as whole brain segmentation, is an important step to remove the non-cerebral tissue such as skin, skull, fat, muscle, and connective tissues. An algorithm is used to remove the non-cerebral tissue such as skin,skull,fat,muscle an connective tissue. Skull Stripping was done using was done using histogram thresholding technique.

### Histogram
Histogram are constructed by splitting the range of the data into equal-sized bins (called classes). Then for each bin, the numbers of points from the data set that fall into each bin are counted.
Vertical axis: Frequency (i.e., counts for each bin)
Horizontal axis: Response variable In image histograms the pixels form the horizontal axis.
In Matlab histograms for images can be constructed using the imhist command.

## Thresholding
Suppose that the gray level histogram corresponds to an image, f(x,y), composed of dark objects in a light background, in such a way that object and background pixels have gray levels grouped into two dominant modes. One obvious way to extract the objects from the background is to select a threshold ‘T’ that separates these modes. Then any point (x,y) for which f(x,y) > T is called an object point, otherwise, the point is called a background point. If two dominant modes characterize the image histogram, it is called a bimodal histogram. Only one threshold is enough for partitioning the image. If for example an image is composed of two types of light objects on a dark background, three or more dominant modes characterize the image histogram.

### Global Histogram Thresholding
This was the technique that was applied throughout segmentation of both skull and tumor. The following were the steps to obtain the results.
1)Select an initial estimate for T
2)Segment the image using T. This will produce two groups of pixels. G1 consisting of all pixels with gray level values >T and G2 consisting of pixels with values <=T.
3)Compute the average gray level values mean 1 and mean 2 for the pixels in regions G1 and G2.
4)Compute a new threshold value T=(1/2)(mean1 +mean2)
5)Repeat steps 2 through 4 until difference in T in successive iterations is smaller than a predefined parameter T0.
The result of which is shown in the images below.





## Feature Extraction
There were 12 features that were extracted on which the images were trained trained. Features included pixel value of the image and Gray Level Co Occurrence Matrix Features(GLCM) including contrast, correlation, homogeneity, energy, dissimilarity, sum of average,sum variance, sum entropy, difference variance, difference entropy and inverse difference.
Gray Level Co Occurrence Matrix
The GLCM is a tabulation of how often different combinations of pixel brightness values (grey levels) occur in an image. It measures consider the relationship between groups of two (usually neighbouring) pixels in the original image. GLCM texture considers the relation between two pixels at a time, called the reference and the neighbour pixel. In the illustration below, the neighbour pixel is chosen to be the one to the east (right) of each reference pixel. This can also be expressed as a (1,0) relation: 1 pixel in the x direction, 0 pixels in the y direction. Each pixel within the window becomes the reference pixel in turn, starting in the upper left corner and proceeding to the lower right. Pixels along the right edge have no right hand neighbour, so they are not used for this count.
Pixel Value
Each of the pixel represented in an image were taken into account by multiplying pixel row by column. For a grayscale image that was taken a pixel value can be defined as as a number that reflects the brightness of an image.

### Contrast
Contrast is the difference in luminance or colour that makes an object (or its representation in an image or display) distinguishable. In visual perception of the real world, contrast is determined by the difference in the color and brightness of the object and other objects within the same field of view. In equations calculation when i and j are equal, the cell is on the diagonal and (i-j)=0. These values represent pixels entirely similar to their neighbour, so they are given a weight of 0.
If i and j differ by 1, there is a small contrast, and the weight is 1. If i and j differ by 2, contrast is increasing and the weight is 4. The weights continue to increase exponentially as (i-j) increases.  The contrast value is obtained by
Contrast weights * horizontal GLCM = multiplication result

### Correlation
The Correlation texture measures the linear dependency of grey levels on those of neighbouring pixels. GLCM Correlation is quite a different calculation from the other texture measures. As a result, it is independent of them (gives different information) and can often be used profitably in combination with another texture measure. It also has a more intuitive meaning to the actual calculated values: 0 is uncorrelated, 1 is perfectly correlated. When an image area is completely uniform, the GLCM variance is 0, just as the first-order image variance is 0. As a result, the denominator of the correlation equation becomes 0, and correlation becomes undefined. GLCM variance is 0 when an area is uniform: This may appear obvious, but to be more rigorous here is the reason. In a normalized GLCM, a uniform image area has a single entry of 1 in the diagonal corresponding to the row and column headed by the original GL value in the pixels of the image (e.g. if all GL values are 2, "1" appears in position i = j = 2 in the GLCM). The mean then becomes  μ = i = j (= 2 in the example given).When calculating the GLCM variance, Pij = 0 for every value except the single entry of 1. The formula collapses to = 1(i - μ)2, but since μ = i, this becomes 1 (i=i)2 = 0.
### Homogeneity
Homogeneity measures the closeness of the distribution of elements in the GLCM to the GLCM diagonal. High values of homogeneity denote the absence of intra-regional changes and locally homogenous distribution in image textures. Homogeneity in an equation is defined as d,θ=i=1∑j=1pd,θ(i,j)1+|i−j|
### Energy
Energy is the square sum of each matrix element, reflects the grayscale distribution homogeneity of images and texture crudeness. Same values of all co-occurrence matrix resulted in small energy profiles; on the contrary, high energy might be expected in case of unequal values among co-occurrence matrix values.
### Dissimilarity
Given two sequences of measurements X = {xi : i = 1, . . . , n} and Y = {yi : i =1, . . . , n}, the similarity (dissimilarity) between them is a measure that quantifies the dependency (independency) between the sequences.A dissimilarity measure D is considered a metric if it produces a higher value as corresponding values in X and Y become less dependent.

The rest of the textural features are secondary and derived from those listed above.
### Sum of average
Average=i=0∑2G-2Px+y(i)
### Sum variance
∑Variance=i=0∑G-1j=0G-1(i-μ)2P(i,j)
### Sum entropy
∑Entropy=-i=2∑2G-2Px+y(i)log(Px+y(i))
### Difference variance
DifferenceVariance=varianceofg_((x-y))
### Difference entropy
DifferenceEntropy=-i=0∑G-1Px+y(i)log(Px+y(i))

# Classification of Healthy and Unhealthy Images
Classification of healthy images is done by identifying the size of the image after segmentation. If the sum of the image was found to be zero the image was classified as normal, and abnormal otherwise. The images below shows two case of both healthy and unhealthy images.

## Classification of High grade Glioma and Low Grade Glioma
Classification of HG and LG is being done by artificial neural networks by using PatternNet which is a type of Feedforward Net algorithm. The training function is Scaled conjugate gradient backpropagation.

## Artificial Neural Network
An artificial neural network is composed of many artificial neurons that are linked together according to specific network architecture. The objective of the neural network is to transform the inputs into meaningful outputs. There are many applications of ANN like controlling the movements of a robot based on self-perception and other information (e.g., visual information); MRI Brain tumour classification and segmentation using ANN.


Figure description: An artificial neural network is an interconnected group of nodes, akin to the vast network of neurons in a brain. Here, each circular node represents an artificial neuron and an arrow represents a connection from the output of one neuron to the input of another.
Typically, neurons are connected in layers, and signals travel from the first (input), to the last (output) layer. Modern neural network projects typically have a few thousand to a few million neural units and millions of connections; their computing power is similar to a worm brain, several orders of magnitude simpler than a human brain. The signals and state of artificial neurons are real numbers, typically between 0 and 1. There may be a threshold function or limiting function on each connection and on the unit itself, such that the signal must surpass the limit before propagating. Back propagation is the use of forward stimulation to modify connection weights, and is sometimes done to train the network using known correct outputs.
Feed-Forward Network


### Feed-forward networks have the following characteristics:
1.	Perceptrons are arranged in layers, with the first layer taking in inputs and the last layer producing outputs. The middle layers have no connection with the external world, and hence are called hidden layers.
2.	Each perception in one layer is connected to every perception on the next layer. Hence information is constantly "fed forward" from one layer to the next. and this explains why these networks are called feed-forward networks.
3.	There is no connection among perceptrons in the same layer.
Recall that a single perception can classify points into two regions that are linearly separable. Now let us extend the discussion into the separation of points into two regions that are not linearly separable. Consider the following network:


The same (x, y) is fed into the network through the perceptrons in the input layer. With four perceptrons that are independent of each other in the hidden layer, the point is classified into 4 pairs of linearly separable regions, each of which has a unique line separating the region.


The top perception performs logical operations on the outputs of the hidden layers so that the whole network classifies input points in 2 regions that might not be linearly separable. For instance, using the AND operator on these four outputs, one gets the intersection of the 4 regions that forms the centre region.


By varying the number of nodes in the hidden layer, the number of layers, and the number of input and output nodes, one can classification of points in arbitrary dimension into an arbitrary number of groups. Hence feed-forward networks are commonly used for classification.
Learning in feed-forward networks belongs to the realm of supervised learning, in which pairs of input and output values are fed into the network for many cycles, so that the network 'learns' the relationship between the input and output.

### Scaled Conjugate Gradient
The basic backpropagation algorithm adjusts the weights in the steepest descent direction (negative of the gradient). This is the direction in which the performance function is decreasing most rapidly. It turns out that, although the function decreases most rapidly along the negative of the gradient, this does not necessarily produce the fastest convergence. In the conjugate gradient algorithms a search is performed along conjugate directions, which produces generally faster convergence than steepest descent directions.
SCG a supervised learning algorithm for feedforward neural networks, and is a member of the class of conjugate gradient methods. Before describing SCG, we recall some key points concerning these methods. Eventually we will discuss the parameters (virtually none) and the complexity of SCG. A Scaled Conjugate Gradient Algorithm is used for Fast Supervised Learning. The algorithm is based upon a class of optimization techniques well known in numerical analysis as the Conjugate Gradient Methods and minimizes errors. SCG uses second order information from the neural network but requires only O(N) memory usage, where N is the number of weights in the network. SCG is fully automated including no user dependent parameters and avoids a time consuming line-search. The scaled conjugate gradient algorithm is based on conjugate directions and this algorithm does not perform a line search at each iteration
Each of the conjugate gradient algorithms that we have discussed so far requires a line search at each iteration. This line search is computationally expensive, since it requires that the network response to all training inputs be computed several times for each search.



