This is a living document detailing upcoming releases of qiskit. Dates and content are subject to change.

## [qiskit](https://github.com/Qiskit/qiskit) (metapackage) 
Key contact: [@mtreinish](https://github.com/mtreinish)  
Current release: 0.26  
https://qiskit.org/documentation/release_notes.html

  * Remove Aqua (at the end of deprecation cycle after final release at the end of June)
  * Remove Ignis (once deprecated 3 months after the deprecation release)


## [qiskit-terra](https://github.com/Qiskit/qiskit-terra/) 
Key contact: [@1ucian0](https://github.com/1ucian0)  
Current release: 0.17

### [0.18](https://github.com/Qiskit/qiskit-terra/milestone/17) 
**(approx. date: June 22nd)**
 * [Enable QV64/128 experiments](https://github.com/qiskit/qiskit-terra/issues/6436):
   * [dynamical decoupling](https://github.com/qiskit/qiskit-terra/issues/6438) (ali)
   * [cplex-based mapper](https://github.com/qiskit/qiskit-terra/issues/6437) (@itoko)
   * [pulse-optimized SU4](https://github.com/qiskit/qiskit-terra/issues/6439) (@ewinston/lev)
 * ID-as-Delay is going to be deprecated (kevin)

### [0.19](https://github.com/Qiskit/qiskit-terra/milestone/18) 
**(approx. date: July 22nd)**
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

### 0.2
**(approx. date: ??)**
 * ??

## [qiskit-nature](https://github.com/Qiskit/qiskit-nature)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: 0.1  

### [0.2](https://app.zenhub.com/workspaces/qiskit-applications-60755aa7f71df80010ea5629/board?releases=607fee8bbee65b9366b361ed&repos=333498711)
**(approx. date: May 10)** It is not confirmed if `VQEProgram` is necessary in nature yet. If not, next release will be June) 
 * `VQEProgram` object for runtime support

### [0.3](https://app.zenhub.com/workspaces/qiskit-applications-60755aa7f71df80010ea5629/board?releases=607fee8bbee65b9366b361ed&repos=333498711)
**(approx. date: End of June)**
 * ??


## [qiskit-finance](https://github.com/Qiskit/qiskit-finance)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: 0.1  
 
### 0.2
**(approx. date: ??)**
 * ??


## [qiskit-machine-learning](https://github.com/Qiskit/qiskit-machine-learning)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: 0.1  
 
### [0.2](https://app.zenhub.com/workspaces/qiskit-applications-60755aa7f71df80010ea5629/board?releases=60761983e04f602731f47292&repos=137125898,331032371,342885422,333498711,329700534)
**(approx. date: end of June)**
 * ??

## [qiskit-ibmq-provider](https://github.com/Qiskit/qiskit-ibmq-provider/) 
Key contact: [@jyu00](https://github.com/jyu00)  
Current release: 0.13  

to be moved and renamed (https://github.com/Qiskit-Partners/qiskit-ibm)
 
### 0.14
**(approx. date: early June, coordinated with qiskit-experiments)**
 * 

### 0.13 May 7th
 * Runtime service support



## [qiskit-experiments](https://github.com/Qiskit/qiskit-experiments)
Key contact: [@coruscating](https://github.com/coruscating)  
Current release: n/a 

### 0.1
**(approx. date: early June)**
 * First release: key experiments like RB, tomography, QV, T1, T2*

## [qiskit-ignis](https://github.com/Qiskit/qiskit-ignis)
Key contact: ??    
Current release: 0.6 

### 0.7
**(approx. date: early June, coordinated with qiskit-experiments)**
 * Deprecates the methods and functions that are going to live in qiskit-experiments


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