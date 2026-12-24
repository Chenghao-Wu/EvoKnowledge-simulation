# Molecular simulation

An ontology of simulation methods, models, force fields and parameters, with facts from 28 papers (2021-2026).

## Finding terms

- `asmo:` ASMO: methods, algorithms, interatomic potentials, parameters and calculated properties. Thermostats, barostats,
  ensembles and k-point meshes are individuals of their class, not subclasses.
- `cmso:`, `mdo:` terms ASMO uses for samples and cells, and for exchange-correlation functionals.
- `ext:` what ASMO lacks: coarse-grained, united-atom and slip-spring models, dissipative particle dynamics, hybrid
  particle-field molecular dynamics, coarse-graining methods, enhanced sampling, more potentials.
- `ent:` entities: the models of the papers and the simulated systems.

## What belongs here

Only simulation. Materials are described in the polymers cartridge. Where a material has an identifier there
(`https://w3id.org/evoknowledge/c/polymers/entity/…`), the same one is used here, only to say which model it was simulated with.

## Reading the values

- A quantity is a class below `asmo:PhysicalQuantity`, `asmo:CalculatedProperty` or `asmo:SimulationParameter`; it is the
  predicate of an observation.
- Every value has a number, a unit, its conditions and the page and quote it comes from.
- `LJ` means reduced Lennard-Jones units and `DPD` reduced dissipative particle dynamics units. Compare such values only
  within the same model, never with values in real units. `1` means dimensionless.
- Models with the same name in two papers can have different parameters. They are separate entities.
