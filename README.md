# ASD-09
# AIM:
Design a 3D solid model of a rectangular cantilever beam (`cantilever beam_212224080007`) and perform a linear static structural simulation in the 3DEXPERIENCE platform using Structural Model Creation and Structural Scenario Creation, ensuring accurate material definition, structured meshing, proper boundary constraints, and reliable structural evaluation.

# DESCRIPTION:
The 3D model and finite element analysis were carried out in the 3DEXPERIENCE platform under `cantilever beam_212224080007`. First, a rectangular prismatic beam was created in Part Design (`3D Shape01415026 A.1`) and assigned a structural steel material (`BHARATHISteel`) with defined mechanical properties. Next, in the Structural Model Creation workbench (`Finite Element Model`), a structured hexahedral mesh (`Mesh (1/1)`) was generated across the solid beam geometry. Finally, in the Structural Scenario Creation workbench (`Structural Analysis Case.1` under `Static Step.1`), a fixed restraint (`Boundary Conditions (1)`) was applied to the left end face to simulate a rigid wall support, and a downward vertical force (`Loads (1)`) was applied to the opposite free end before executing the solver (`Result Of Structural Analysis`).

The main aim of this simulation exercise is to demonstrate end-to-end finite element analysis (FEA) workflows in 3DEXPERIENCE, from CAD modeling and material assignment to meshing, constraint/load setup, and static structural solving. This process helped in understanding how boundary conditions, load orientations, and mesh discretization govern cantilever beam deflection and stress analysis.

# CHALLENGES FACED TO DEVELOP:
While setting up and running the cantilever beam simulation in 3DEXPERIENCE, ensuring proper linkage between the 3D geometry, assigned material (`BHARATHISteel`), and solid section properties required careful verification. Selecting the exact end faces for the fixed clamp restraint and the downward transverse load without applying conflicting constraints also required attention. Additionally, encountering initial solver execution issues (`Simulation failed`) required diagnosing prerequisite steps in the Assistant panel—verifying mesh connectivity, solid property assignments, and load/restraint definitions—before successfully running the static analysis. Overall, managing finite element discretization, verifying simulation setup prerequisites, and troubleshooting solver errors were the primary challenges during development.

# SOLID MODELS:

<img width="1600" height="620" alt="21222408007_simu_1" src="https://github.com/user-attachments/assets/b7a7a152-751a-40ae-9b35-e943e4d3ce96" />


# INFERENCE:
The cantilever beam structural simulation developed in 3DEXPERIENCE demonstrates how 3D solid models can be discretized into finite elements and evaluated under static loading conditions. It highlights the importance of accurate material assignment, structured meshing, proper boundary restraint placement, and systematic verification of simulation prerequisites. Overall, this exercise strengthens practical proficiency in finite element modeling, static structural simulation, and solver troubleshooting within the 3DEXPERIENCE platform.
