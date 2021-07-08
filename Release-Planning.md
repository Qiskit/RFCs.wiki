This is a living document detailing upcoming releases of qiskit. Dates and content are subject to change.

## [qiskit](https://github.com/Qiskit/qiskit) (metapackage) 
Key contact: [@mtreinish](https://github.com/mtreinish)  
Current release: 0.27  
https://qiskit.org/documentation/release_notes.html

  * Remove Aqua (at the end of deprecation cycle after final release at the end of June)
  * Remove Ignis (once deprecated 3 months after the deprecation release)


## [qiskit-terra](https://github.com/Qiskit/qiskit-terra/) 
Key contact: [@1ucian0](https://github.com/1ucian0)  
Current release: 0.17

### [0.18](https://github.com/Qiskit/qiskit-terra/milestone/17) 
**(approx. date: July 2nd)**
 * [Enable QV64/128 experiments](https://github.com/qiskit/qiskit-terra/issues/6436):
   * [dynamical decoupling](https://github.com/qiskit/qiskit-terra/issues/6438) (ali)
   * [cplex-based mapper](https://github.com/qiskit/qiskit-terra/issues/6437) (@itoko)
   * [pulse-optimized SU4](https://github.com/qiskit/qiskit-terra/issues/6439) (@ewinston/lev)
 * ID-as-Delay is going to be deprecated (kevin)

### [0.19](https://github.com/Qiskit/qiskit-terra/milestone/18) 
**(approx. date: mid-August)**
 * Initial QASM3 i/o support (luciano)
 * control flow in circuits (kevin)
 * inserting simulator errors in circuits (itoko and chris)
 * Introduction of a Quantum Program for near-time-computing (lev)



## [qiskit-aer](https://github.com/Qiskit/qiskit-aer) 
Current release: 0.8  
Key contact: [@chriseclectic](https://github.com/chriseclectic)  

### 0.9
**(approx. date: ??)**
 * ??


## [qiskit-optimization](https://github.com/Qiskit/qiskit-optimization)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: 0.1    

### [0.2](https://app.zenhub.com/workspaces/qiskit-applications-60755aa7f71df80010ea5629/board?releases=Z2lkOi8vcmFwdG9yL1JlbGVhc2UvNTk4NzA&repos=329700534)
**(approx. date: with terra 0.18)**
 * [Gurobi Optimizer](https://github.com/Qiskit/qiskit-optimization/pull/45)
 * [Model translation framework](https://github.com/Qiskit/qiskit-optimization/pull/122)
 * [Indicator constraint](https://github.com/Qiskit/qiskit-optimization/pull/151)
 * [Code cleanup](https://github.com/Qiskit/qiskit-optimization/pull/114)
 * [Bug fixes](https://github.com/Qiskit/qiskit-optimization/pull/97)

## [qiskit-nature](https://github.com/Qiskit/qiskit-nature)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: 0.1  

### [0.2](https://app.zenhub.com/workspaces/qiskit-applications-60755aa7f71df80010ea5629/board?releases=60761983e04f602731f47292&repos=137125898,331032371,342885422,333498711,329700534)
**(approx. date: ??)**
 * [Updated Drivers](https://github.com/Qiskit/qiskit-nature/issues/147)
 * [New QMolecule object](https://github.com/Qiskit/qiskit-nature/issues/148)
 * [Protein Folding](https://github.com/Qiskit/qiskit-nature/issues/150)

## [qiskit-finance](https://github.com/Qiskit/qiskit-finance)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: 0.1  
 
### 0.2
**(approx. date: with terra 0.18)**
 * [Enhance PortfolioOptimization](https://github.com/Qiskit/qiskit-finance/pull/57)


## [qiskit-machine-learning](https://github.com/Qiskit/qiskit-machine-learning)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: 0.1  
 
### [0.2](https://app.zenhub.com/workspaces/qiskit-applications-60755aa7f71df80010ea5629/board?releases=607fee8bbee65b9366b361ed&repos=333498711)
**(approx. date: with terra 0.18)**
 * [improvements in performance](https://github.com/qiskit/qiskit-machine-learning/issues/57)
 * [Migrate QGANs to new interfaces](https://github.com/qiskit/qiskit-machine-learning/issues/48)
 * Improve PyTorch integration

## [qiskit-ibmq-provider](https://github.com/Qiskit/qiskit-ibmq-provider/) 
Key contact: [@jyu00](https://github.com/jyu00)  
Current release: 0.14  

To be moved and renamed (https://github.com/Qiskit-Partners/qiskit-ibm)
 
### 0.15
**(approx. date: with terra 0.18)**

 * Qiskit Runtime support - remove pickle as serializer

### 0.16
**(approx. date: late July, coordinated with qiskit-experiments)**

 * Updated ResultsDB interface for qiskit-experiments

## [qiskit-experiments](https://github.com/Qiskit/qiskit-experiments)
Key contact: [@coruscating](https://github.com/coruscating)  
Current release: n/a 

### 0.1
**(approx. date: late July)**
 * First release: RB, tomography, QV, T1, T2*, spectroscopy, discriminator, simple calibrations
 * Support for ResultsDB for every released experiment

## [qiskit-runtime](https://github.com/Qiskit-Partners/qiskit-runtime)
Key contact: [@jyu00](https://github.com/jyu00)  
Current release: n/a 

### 0.1
**(approx. date: ??)**
 * 

## [qiskit-ignis](https://github.com/Qiskit/qiskit-ignis)
Key contact: None  
Current release: 0.6  
Mostly frozen. All new development should live in qiskit-experiments.    

### 0.7
**(approx. date: late June, coordinated with qiskit-experiments)**
 * small additions in topological codes
 * Deprecates the methods and functions that are going to live in qiskit-experiments
 * Once release, it will be in _maintenance and compatibility fixes only_ state until retirement. 
 
***

# Deprecated packages



## [qiskit-aqua](https://github.com/Qiskit/qiskit-aqua) 
Current release: 0.9
  
To be archived no sooner than July 2nd, 2021.  
The code included in qiskit-aqua was split out to separate application repositories, with core algorithm and operator function moving to qiskit-terra.


***


## Template:
```
## [repo name](repo link)
Key contact: [github user keeping this list updated](link github user keeping this list updated)

###  [next version number](link to the milestone if exists) 
**(approx. date: date or approximated date of release)**
 * Epic description (optional: a link to the epic issue in the repo)
 * Epic description...

```