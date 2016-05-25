#Physical properties from experiment

## Short term:
* **mass density of neat liquid**
* **mass density of binary mixture**
* **enthalpy of mixing of binary mixture ("excess enthalpy" in ThermoML I believe)**
* **enthalpy of vaporization**
* (isobaric) heat capacity of pure solution (could be intermediate term if that helps)
* excess (isobaric) heat capacity of mixture (could be intermediate term if that helps)

**Boldface** for highest priority.

## Intermediate term: 
* speed of sound in neat liquid
* speed of sound in binary mixture
* solvation free energy of molecule A in liquid B or mixture of B and C (or activity coefficient of A in B or A in B and C)
* derivative properties from solvation free energies:
 * log P between phases 
 * relative solubility (same solute, different solvents)
* dielectric constant (pure solution or binary mixture)
* infinite dilution activity coefficient of molecule A in solvent B (or more generally, in specified mixture)

## Long term: 
* intramolecular NOEs of molecule A in solvent B
* lots of other thermo properties to be identified (Bryce and Michael are working on this)
* *maybe* enthalpy of fusion of neat liquid (pure solvent molar enthalpy in ThermoML)
* log D

# Physical properties from QM #

We probably also need to think about how we would handle physical properties we might obtain from other, such as non-experimental, sources and whether they would fit into the same framework. For example, what if we have a bunch of QM data on, say, bond angles and we'd like to compute all the bond angles in our system to compare with such data? Would we be using `PropertyCalculator` to do this, or a different tool? 