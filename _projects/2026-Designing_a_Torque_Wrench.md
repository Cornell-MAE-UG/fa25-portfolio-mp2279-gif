---
layout: accordion
title: Torque Wrench Design
description: Class Project, Mechanics of Materials
technologies: [Mechanical Design, FOS and Deflection Calculations, Material Selection, Python, CAD, FEM Analysis]
image: 

accordion:
  - title: Design Criteria
    content: |
        In this assignment, I will be designing a non-ratcheting horizontally-indicating torque wrench with a 3/8 in drive that is rated for 600 in-lbf. The design criteria that must be met are as follows:
        - The wrench must sustain a fully reversed torque of plus/minus 600 in-lbf for 10^5 cycles.
        - The wrench must deflect at least 1 in when 600 in-lbf is applied.
        - The wrench must have a safety factor Xo = 2 for yield or brittle failure.
        - The wrench must have a safety factor of Xk = 2 for crack growth (assuming an edge crack of 0.04 in depth).
        - The wrench must have a stress safety factor of Xs = 1.5.
        - The material chosen must be low cost.
        - The material chosen must have good machineability.
        - The material must be relatively light so that it is easier for the user to operate.
        - The material must be recyclable.
        - The material must be corrosion resistant.

        In addition, I am enforcing another criterion (beyond the assignment) that the material must not be brittle (i.e. it must be relatively ductile) due to safety concerns regarding brittle failure, which can be sudden, unprecedented, and potentially cause injury to the user.
  - title: Hand Calculation Python Code
    content: |
        import math

        #Design Reqs
        M= 600.0 #in-lbf
        min_deflection = 1.0 #in
        FOS_yb = 2.0 #either for yield or brittle failure
        FOS_crack_growth = 2.0 #edge crack of below depth
        crack_depth = 0.04 #in
        FOS_fatigue_stress = 1.5
        
        #initialize
        good_design = True
        
        #Design Inputs
        name = 'CARBON STEEL, AISI 1144, normalized'
        b = 0.25 #in
        L = 26.0 #in
        h = 0.6 #in
        E = 30 * 10**6 #psi
        nu = 0.29
        sigma_u = 97.0 * 10**3 #psi
        KIC = 59.15 * 10**3 #psi sqrt in
        sigma_fatigue = 68.0 * 10**3 #psi
        rho = 0.2835 #lb/in^3
        cost = 0.59 #USD/lb
        recyclable = 'yes'
        fresh_water_resistance = 'acceptable'
        machinability = 'good'
        
        #Calculations of Useful Values
        I = (b*(h**3))/12
        P = M/L #lbf
        
        print(f"CONSIDERING MATERIAL: {name}")
        print(f"TESTING: LENGTH {L} in, WIDTH {h} in, THICKNESS {b} in")
        print("--------------------------------------------------------")
        print("--------------------------------------------------------")
        
        
        #Finding material's load point deflection
        mat_u_max = (P * L**3)/(3*E*I)
        print(f"load point deflection = {mat_u_max:.3f} in")
        if mat_u_max >= min_deflection:
            print("CRITERIA: PASSED")
        else:
            print("CRITERIA: FAILED")
            good_design = False
            
        #Finding material's max normal stress
        mat_sigma_max = ((M*(h/2))/I) /1000 #ksi #edge of beam
        print(f"max normal stress = {mat_sigma_max:.2f} ksi")
            
        print("--------------------------------------------------------")
        print("--------------------------------------------------------")
        
        #finding the safety factor for strength
        #only considering ductile materials since brittle materials have the risk of sudden failure & potential user injury
        mat_FOS_yield = (sigma_u/mat_sigma_max)/1000 #ksi
        
        print(f"safety factor for strength = {mat_FOS_yield:.2f}")
        
        if mat_FOS_yield > FOS_yb:
            print("CRITERIA: PASSED")
        else:
            print("CRITERIA: FAILED")
            good_design = False
            
        #finding the safety factor for crack growth, assuming an edge crack
        if crack_depth/h <=0.4:
            F = 1.12
        else: #simplifying assumption: crack_dist/h is ~2
            alpha = crack_depth/h
            num = 1.99 - alpha*(1-alpha)*(2.15 - 3.93*alpha + 2.7*alpha**2)
            den = math.sqrt(math.pi)*(1+2*alpha)*(1-alpha)**(3/2)
            F = num/den
        
        Sg = (6*M)/(b* h**2)
        KI = F*Sg*math.sqrt(math.pi*crack_depth)
        mat_FOS_fracture = KIC/KI
        
        print(f"safety factor for crack growth = {mat_FOS_fracture:.2f}")
        if mat_FOS_fracture > FOS_crack_growth:
            print("CRITERIA: PASSED")
        else:
            print("CRITERIA: FAILED")
            good_design = False
        
        #finding the safety factor for fatigue
        mat_sigma_min = ((M*(-1*h/2))/I) /1000 #ksi #on the other edge of the beam
        sigma_m = (mat_sigma_max + mat_sigma_min)/2
        sigma_a = mat_sigma_max - sigma_m
        mat_FOS_fatigue = (sigma_fatigue/sigma_a)/1000 #convert sigma_fatigue to ksi
        print(f"safety factor for fatigue = {mat_FOS_fatigue:.2f}")
        if mat_FOS_fatigue > FOS_fatigue_stress:
            print("CRITERIA: PASSED")
        else:
            print("CRITERIA: FAILED")
            good_design = False
        
        print("--------------------------------------------------------")
        print("--------------------------------------------------------")
        
        mat_vol = b*L*h #in^3
        mat_mass = rho * mat_vol
        print(f"weight = {mat_mass:.2f} lb")
        mat_cost = cost*mat_mass
        print(f"material cost = {mat_cost:.2f} USD")
        print(f"Recyclable, {recyclable}")
        print(f"Resistance to fresh water corrosion, {fresh_water_resistance}")
        print(f"Machinability rating, {machinability}")
        
        print("--------------------------------------------------------")
        print("--------------------------------------------------------")
        
        if good_design == False:
            print("FAILED CRITICAL CRITERIA: DO NOT USE")
        else:
            print("CRITICAL CRITERIA PASSED: POTENTIALLY VIABLE")

  - title: Hand Calculation Inputs and Results
    content: |
        INPUTS:

        name = 'CARBON STEEL, AISI 1144, normalized'
        b = 0.25 #in
        L = 26.0 #in
        h = 0.6 #in
        E = 30 * 10**6 #psi
        nu = 0.29
        sigma_u = 97.0 * 10**3 #psi
        KIC = 59.15 * 10**3 #psi sqrt in
        sigma_fatigue = 68.0 * 10**3 #psi
        rho = 0.2835 #lb/in^3
        cost = 0.59 #USD/lb
        recyclable = 'yes'
        fresh_water_resistance = 'acceptable'
        machinability = 'good'


        RESULTS:

        CONSIDERING MATERIAL: CARBON STEEL, AISI 1144, normalized
        TESTING: LENGTH 26.0 in, WIDTH 0.6 in, THICKNESS 0.25 in
        --------------------------------------------------------
        --------------------------------------------------------
        load point deflection = 1.001 in
        CRITERIA: PASSED
        max normal stress = 40.00 ksi
        --------------------------------------------------------
        --------------------------------------------------------
        safety factor for strength = 2.42
        CRITERIA: PASSED
        safety factor for crack growth = 3.72
        CRITERIA: PASSED
        safety factor for fatigue = 1.70
        CRITERIA: PASSED
        --------------------------------------------------------
        --------------------------------------------------------
        weight = 1.11 lb
        material cost = 0.65 USD
        Recyclable, yes
        Resistance to fresh water corrosion, acceptable
        Machinability rating, good
        --------------------------------------------------------
        --------------------------------------------------------
        CRITICAL CRITERIA PASSED: POTENTIALLY VIABLE

  - title: CAD Model of Design
    content: |
        Coming soon!
  - title: FEM Analysis Results
    content: |
        Coming soon!
  - title: Summary of Results
    content: |
        Coming soon!
  - title: Reflection
    content: |
        Coming soon! 

    
    




---
