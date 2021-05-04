# Function Description

# pyOMA.MaC

**MaC***(Fi1, Fi2):*

This function returns the Modal Assurance Criterion (MAC) for two mode shape vectors.
    
If the input arrays are in the form (n,) (1D arrays) the output is a scalar, if the input are in the form (n,m) the output is a (m,m) matrix (MAC matrix).

**Parameters**

-   **Fi1: array (1D or 2D)**

First mode shape vector (or matrix).

-   **Fi2: array (1D or 2D)**

Second mode shape vector (or matrix).

**Returns**
-   **MAC : float or (2D array)**

Modal Assurance Criterion

# pyOMA.Exdata

**Exdata***():*

This function generates a time history of acceleration for a 5 DOF system.
    
The function returns a (360001,5) array and a tuple containing: the natural frequencies of the system (fn = (5,) array); the unity displacement normalised mode shapes matrix (FI_1 = (5,5) array); and the damping ratios (xi = float)

**Returns**

-   **acc : 2D array**

Time histories of the 5 DOF of the system.  

-   **(fn, FI_1, xi) : tuple**
Tuple containing the natural frequencies (fn), the mode shape matrix (FI_1), and the damping ratio (xi) of the system.


# pyOMA.SSIcovStaDiag

**SSIcovStaDiag**(*data, fs, br, [ordmax=[None], lim=[(0.01,0.05,0.02,0.1)],
method=['1']]*)

This function perform the covariance-driven Stochastic sub-Space Identification algorithm.
The function returns the Stabilization Diagram (Plot) for the given data. Furthermore it returns a dictionary that contains the results needed by the function SSImodEX().

**Parameters**
-   **data: 2D array**

The time history records (N°data points x N°channels).

-   **fs: float**

Sampling frequency of the time series.

-   **br: int**

Number of block rows.

-   **ordmax: None or int, optional**

The maximum model order to use in the construction of the stabilisation diagram. None (default) is equivalent to the maximum allowable model order equal to br*data.shape[1].

-   **lim: tuple, optional**

Limit values to use for the stability requirements of the poles. The first three values are used to check the stability of the poles.
- Frequency: (f(n)-f(n+1))/f(n) < lim[0] (default to 0.01)  
- Damping: (xi(n)-xi(n+1))/xi(n) < lim[1] (default to 0.05)  
- Mode shape: 1-MAC((phi(n),phi(n+1)) < lim[2] (default to 0.02)  

The last value (lim[3]) is used to remove all the poles that have a higher damping ratio (default to 0.1, N.B. in structural dynamics we usually deal with underdamped system)

-   **method: {‘1’, ’2’}, optional**

Method to use in the estimation of the state matrix A:
- method "1" (default) : the first method takes advantages of the shift structrure of the observability matrix.
- method "2" : the second method is based on the decomposition property of the one-lag shifted Toeplitz matrix.

**Returns**

- fig1 : matplotlib figure

Stabilisation diagram. 
Take advantage of the mplcursors module to identify the stable poles.
- Results : dictionary

Dictionary of results.
This dictionary will be passed as argument to the SSImodEX() function.

References

Rainieri, Carlo, and Giovanni Fabbrocino. "Operational modal analysis of civil
engineering structures." *Springer, New York* 142 (2014): 143.

Brincker, Rune, and Carlos Ventura. *Introduction to operational modal
analysis*. John Wiley & Sons, 2015.

Peeters, Bart. "System identification and damage detection in civil
engeneering." (2000).

Van Overschee, Peter, and B. L. De Moor. *Subspace identification for linear
systems: Theory—Implementation—Applications*. Springer Science & Business Media,
2012.

# pyOMA.SSIdatStaDiag

**SSIdatStaDiag**(*data, fs, br, [ordmax=[None], lim=[(0.01,0.05,0.02,0.1)],
method=['1']]*)

This function perform the Data-driven Stochastic sub-Space Identification algorithm.

The function returns the Stabilization Diagram (Plot) for the given data. Furthermore it returns a dictionary that contains the results needed by the function SSImodEX().

**Parameters**

-   **data: 2D array**

The time history records (N°data points x N°channels).

-   **fs: float**

Sampling frequency of the time series.

-   **br: int**

Number of block rows.

-   **ordmax: None or int, optional**

The maximum model order to use in the construction of the stabilisation diagram. None (default) is equivalent to the maximum allowable model order equal to br*data.shape[1].

-   **lim: tuple, optional**

Limit values to use for the stability requirements of the poles. The first three values are used to check the stability of the poles.
- Frequency: (f(n)-f(n+1))/f(n) < lim[0] (default to 0.01)  
- Damping: (xi(n)-xi(n+1))/xi(n) < lim[1] (default to 0.05)  
- Mode shape: 1-MAC((phi(n),phi(n+1)) < lim[2] (default to 0.02)  

The last value (lim[3]) is used to remove all the poles that have a higher damping ratio (default to 0.1, N.B. in structural dynamics we usually deal with underdamped system)

-   **method: {‘1’, ’2’}, optional**

Method to use in the estimation of the state matrix A:
- method "1" (default) : the first method uses the kalman state sequence S_(i+1)
- method "2" : the second method takes advantages of the shift of the observability matrix

**Returns**

- fig1 : matplotlib figure

Stabilisation diagram. 
Take advantage of the mplcursors module to identify the stable poles.
- Results : dictionary

Dictionary of results.
This dictionary will be passed as argument to the SSImodEX() function.

References

Rainieri, Carlo, and Giovanni Fabbrocino. "Operational modal analysis of civil
engineering structures." *Springer, New York* 142 (2014): 143.

Brincker, Rune, and Carlos Ventura. *Introduction to operational modal
analysis*. John Wiley & Sons, 2015.

Peeters, Bart. "System identification and damage detection in civil
engeneering." (2000).

Van Overschee, Peter, and B. L. De Moor. *Subspace identification for linear
systems: Theory—Implementation—Applications*. Springer Science & Business Media,
2012.

# pyOMA.SSIModEX

**SSIModEX***(FreQ, Results, [deltaf=[0.05], aMaClim=[0.95]]):*
   
This function extracts the modal properties (frequencies, damping ratios, mode shapes) and returns the results organised in a dictionary.
    
This function takes as second argument the results from either SSIdatStaDia() or SSIcovStaDia() functions.

**Parameters**

-   **FreQ: array (or list)**

Array containing the frequencies, identified from the stabilisation diagram, which we want to extract.

-   **Results: dict**

Dictionary of results (returned by either SSIcovStaDiag or SSIdatStaDiag).

-   **deltaf: float, optional**

Tolerance to use when searching for FreQ[i] in the results. Default to 0.05.

-   **aMaClim: float, optional**

Modal Assurance Criterion limit value. The poles which have a MAC value less
than aMaClim are excluded from the calculation of the statistics of the modal
properties.

**Returns**

-   **Results: dictionary**

Dictionary containing the modal properties (frequencies, damping ratios, mode shapes) of the system.

References

Rainieri, Carlo, and Giovanni Fabbrocino. "Operational modal analysis of civil
engineering structures." *Springer, New York* 142 (2014): 143.

Brincker, Rune, and Carlos Ventura. *Introduction to operational modal
analysis*. John Wiley & Sons, 2015.

Peeters, Bart. "System identification and damage detection in civil
engeneering." (2000).

Van Overschee, Peter, and B. L. De Moor. *Subspace identification for linear
systems: Theory—Implementation—Applications*. Springer Science & Business Media,
2012.

# pyOMA.FDDsvp

**FDDsvp***(data, fs, [df=[0.01], pov=[0.5], window=['hann']]):*
    
This function perform the Frequency Domain Decomposition algorithm.
    
The function return the plot of the singular values of the power spectral density. The cross power spectral density is estimated using scipy.signal.csd() function, which in turn is based on Welch's method. Furthermore it returns a dictionary that contains the results needed by the function FDDmodEX().

**Parameters**

-   **data: array**
        
The time history records (Ndata x Nchannels).

-   **fs: float**

Sampling frequency of the time series.

-   **df: float, optional**

Desired frequency resolution. Default to 0.01 (Hz).

-   **pov: float, optional**

Percentage of overlap between segments. Default to 50%.

-   **window: str or tuple or array like, optional**

Desired window to use. Window is passed to scipy.signal's get_window function (see SciPy.org for more info). Default to "hann" which stands for a “Hanning” window.

**Returns**

-   **fig1: Figure**

Plot of the singular values of the power spectral matrix.

-   **Results: dictionary**

Dictionary of results to be passed to FDDmodEX()

Notes

The PSD matrix is estimated using “Welch’s method” (through scipy.signal.csd
function). The length of each segment (parameter “nperseg” of the function
scipy.signal.csd) is defined by the frequency resolution parameter “df” through
the relation “nperseg=fs/df”. The window used is passed to scipy.signal.csd
through the window parameter (default “hann”). The overlap between segments can
be passed to scipy.signal.csd through the “pov” parameter (default 0.5), which
is related to the parameter “noverlap” of the scipy.signal.csd function through
the expression “noverlap = nperseg // (1/pov)”.

References

Rainieri, Carlo, and Giovanni Fabbrocino. "Operational modal analysis of civil
engineering structures." *Springer, New York* 142 (2014): 143.

Brincker, Rune, and Carlos Ventura. *Introduction to operational modal
analysis*. John Wiley & Sons, 2015.

Peeters, Bart. "System identification and damage detection in civil
engeneering." (2000).

Van Overschee, Peter, and B. L. De Moor. *Subspace identification for linear
systems: Theory—Implementation—Applications*. Springer Science & Business Media,
2012.

# pyOMA.FDDmodEX

**FDDmodEX***(FreQ, Results, [ndf=[2]]):*

This function returns the modal parameters estimated according to the Frequency Domain Decomposition method.

**Parameters**

-   **FreQ: array (or list)**

Array containing the frequencies, identified from the singular values plot, which we want to extract.

-   **Results: dict**

Dictionary of results obtained from FDDsvp().

-   **ndf: float, optional**

Number of spectral lines in the proximity of FreQ[i] where the peak is searched.

**Returns**
-   **fig1 : figure**

Stabilisation diagram

-   **Results: dictionary**

Dictionary of results

References

Rainieri, Carlo, and Giovanni Fabbrocino. "Operational modal analysis of civil
engineering structures." *Springer, New York* 142 (2014): 143.

Brincker, Rune, and Carlos Ventura. *Introduction to operational modal
analysis*. John Wiley & Sons, 2015.

Peeters, Bart. "System identification and damage detection in civil
engeneering." (2000).

Van Overschee, Peter, and B. L. De Moor. *Subspace identification for linear
systems: Theory—Implementation—Applications*. Springer Science & Business Media,
2012.

# pyOMA.EFDDmodEX

**EFDDmodEX***(FreQ, Results, [ndf=[2], MAClim=[0.85], sppk=[3], npmax=[20],*
*method=['FSDD'], plot=[False]):*

This function returns the modal parameters estimated according to the enhanced version of the Frequency Domain Decomposition method.

**Parameters**

-   **FreQ: array (or list)**

Array containing the frequencies, identified from the singular values plot, which we want to extract.

-   **Results: dict**

Dictionary of results (returned by FDDsvp).

-   **ndf: float, optional**

Number of spectral lines in the proximity of FreQ[i] where the peak is searched.

-   **MaClim: float, optional**

MAC rejection level for the extraction of the SDOF bell function.

-   **sppk: int, optional**

Number of peaks to skip at the beginning of the autocorrelation  function when calculating the damping ratio (through the fit on the log decrement)

-   **npmax: int, optional**

Number of (consecutive) points to use in the autocorrelation function calculating the damping ratio (through the fit on the log decrement)

-   **method: {‘FSDD’, ’EFDD’}, optional**

Method used to extract the SDOF bell function. Default to "FSDD", uses the Frequency Spatial Domain Decomposition algorithm. Method "EFDD" uses the classical Enhanced Frequency Domain Decomposition algorithm.

-   **plot : True or False, optional**
Wether to plot or not the results. Defalut to False.

**Returns**

-   **fig: Figure**

Stabilisation diagram

-   **Results: dictionary**

Dictionary of results

References

Rainieri, Carlo, and Giovanni Fabbrocino. "Operational modal analysis of civil
engineering structures." *Springer, New York* 142 (2014): 143.

Brincker, Rune, and Carlos Ventura. *Introduction to operational modal
analysis*. John Wiley & Sons, 2015.

Peeters, Bart. "System identification and damage detection in civil
engeneering." (2000).

Van Overschee, Peter, and B. L. De Moor. *Subspace identification for linear
systems: Theory—Implementation—Applications*. Springer Science & Business Media,
2012.

