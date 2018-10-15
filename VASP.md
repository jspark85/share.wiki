**backup**

* mkdir temp ; cp POSCAR CONTCAR OUTCAR INCAR KPOINTS temp 

**POSCAR**

    Si
    5.43
    0.5 0.5 0.0
    0.0 0.5 0.5
    0.5 0.0 0.5
    2
    Selective dynamics
    cartesian
    0 0 0
    0.25 0.25 0.25

**KPOINTS**

    KPOINTS
    0              ! 0 = automatic generation
    Gamma          ! Gamma vs Monkhorst
    4  4  4        ! grid
    0. 0. 0.       ! shift

**INCAR for getting PARCHG files**

    LPARD = .TRUE.
    IBAND = Number(s)
    #EINT 
    KPUSE = Number(s)
    LSEPB = .TRUE.
    LSEPK = .TRUE.
    ISTART = 1

* [8.8 Band decomposed chargedensity (parameters)](http://cms.mpi.univie.ac.at/vasp/guide/node145.html)
* [Dimension](https://cms.mpi.univie.ac.at/vasp/vasp/CHGCAR_file.html)
* `grep "\*\*" PARCHG*`

**LDA+U**

    LDAU = .TRUE. 
    LDAUTYPE = 2 
    LDAUL = 2 2 0 0 
    LDAUU = 6 6 0 0
    LDAUJ = 0 0 0 0
    LMAXMIX = 4

See [On site Coulomb interaction LSDAU](https://cms.mpi.univie.ac.at/vasp/vasp/On_site_Coulomb_interaction_L_S_DA_U.html)

**HSE calculation**

    LHFCALC = .TRUE.
    PRECFOCK = FAST
    ALGO    = Normal or Damped
    LSUBROT = .TRUE.
    TIME    = 0.30   (Timestep for IALGO5X)
    HFSCREEN= 0.20  (Switch to screened exchange-HSE06)

See [Typical_hybrid_functional_Hartree_Fock_calculations](https://cms.mpi.univie.ac.at/vasp/vasp/Typical_hybrid_functional_Hartree_Fock_calculations.html)

**Band structure calculation**

* There are three procedures. See [Example](https://cms.mpi.univie.ac.at/wiki/index.php/Si_bandstructure)
* Check magnetic moment (LORBIT = 11) when you perform spin-polarized calculations, especially when you perform non-self- consistent-field calculations.
*  `k-point    10`

**Dielectric function**

* [LOPTICS](https://cms.mpi.univie.ac.at/wiki/index.php/LOPTICS) Find "REAL DIELECTRIC FUNCTION"
* [Dielectric properties of SiC](https://cms.mpi.univie.ac.at/wiki/index.php/Dielectric_properties_of_SiC)
* [Improving the dielectric function](https://cms.mpi.univie.ac.at/wiki/index.php/Improving_the_dielectric_function)
* `k-point     1 :       0.0000    0.0000    0.0000`
* `band No.  band energies     occupation`

**Convergence**

    ALGO = Damped or All
    LSUBROT = .TRUE.
    AMIX=0.1 ; BMIX=0.01
    BMIX=3.0 ; AMIN=0.01

**Wannier90**

    NBANDS = 
    LWANNIER90 = .TRUE.
    ALGO = None
    NELMIN = 0
    ISTART = 1
    #NPAR

See [IALGO](https://cms.mpi.univie.ac.at/wiki/index.php/IALGO) and [ALGO](https://cms.mpi.univie.ac.at/wiki/index.php/ALGO)

**Polarization**

* [Tutorial 4: Polarization in GaN](https://github.com/spichardo/BerryPI/wiki/Tutorial-4:-Polarization-in-GaN)
* [LCALCPOL](https://cms.mpi.univie.ac.at/wiki/index.php/LCALCPOL)
* [LBERRY](https://cms.mpi.univie.ac.at/wiki/index.php/LBERRY)

**ICORELEVEL**

    ICORELEVEL = 2
    CLNT = 4
    CLN =  1
    CLL =  0
    CLZ =  1

* ALGO = Damped vs. Normal

**Reduce calculation size**
* NKRED, NKREDX, NKREDY, NKREDZ

**Vibrational frequency**

* [dynmat](http://theory.cm.utexas.edu/vtsttools_old/dynmat/)
* [Vibrational frequencies of CO on Ni 111 surface](https://cms.mpi.univie.ac.at/wiki/index.php/Vibrational_frequencies_of_CO_on_Ni_111_surface)

**Automation**

* [Custodian](https://materialsproject.github.io/custodian/index.html#)