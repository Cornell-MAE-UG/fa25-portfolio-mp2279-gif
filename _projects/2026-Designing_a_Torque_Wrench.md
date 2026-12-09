---
layout: accordion
title: Torque Wrench Design
description: Class Project, Mechanics of Materials
technologies: [Mechanical Design, FOS and Deflection Calculations, Material Selection, Python, CAD, FEM Analysis]
image: /assets/images/TorqueWrench_FEMStress2.png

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
  - title: Python Code for Analytical Calculations
    content: |
        The following Python code (written on Spyder) uses input design dimensions and material properties in order to calculate the load point deflection, maximum normal stress, safety factor for strength, safety factor for crack growth, and safety factor for fatigue. These values are then compared to the relevant design criteria as listed above, with a PASS/FAIL result printed alongside the calculated values.

    images:
      - path: "/assets/images/MATERIALS_CODE_1.png"
        alt: "Code"
        class: "project-image"
      - path: "/assets/images/MATERIALS_CODE_2.png"
        alt: "Code"
        class: "project-image"
      - path: "/assets/images/MATERIALS_CODE_3.png"
        alt: "Code"
        class: "project-image"
      - path: "/assets/images/MATERIALS_CODE_4.png"
        alt: "Code"
        class: "project-image"
  - title: Python Helper Code & Material Selection Process
    content: |
        The following Python code (written on Spyder) uses the input design dimensions and the required deflection and factor of safety values in order to calculate the necessary material properties (maximum E, minimum strength and toughness).

        While designing, I made sure that the width was at least 0.6 inches in order to accommodate the 3/8-inch drive that would be attached (and filleted). Since I needed to keep moment of inertia I relatively low in order to meet the deflection criteria, I kept the thickness low to keep the width at its desired valve and prevent the handle length from getting too long (in general, I wanted it to be a few feet at maximum so that it is the design could be reasonably used). Using these values, I wrote the helper code script to get an idea of the material properties I would need to achieve the design and used a layered search on Granta to select the material that met all the criteria. If no materials that met all the criteria were found, I went back and revised the dimensions in the helper code until I found a material that worked.

    images:
      - path: "/assets/images/MATERIALS_CODE_HELPER.png"
        alt: "Code"
        class: "project-image"
  - title: Analytical Calculations Inputs and Results
    content: |
          Here are my final code inputs (sourced from the Granta platform) and outputs. Ultimately, I chose normalized Carbon Steel AISI 1144 for my design material due to its high strength and high fracture toughness. The material also met the recyclability and machineability requirements, and it had an acceptable corrosive resistance. My code outputs show that the deflection and safety factor criteria were all met by my design, with a load point deflection of 1.001 inches and a maximum normal stress of 40.00 ksi. The design's weight was calculated to be 1.11 pounds, with a cost of $0.65.
    images:
      - path: "/assets/images/Torque_Wrench_Inputs.png"
        alt: "Code Inputs"
        class: "project-image"
      - path: "/assets/images/Torque_Wrench_Results.png"
        alt: "Hand Calculation Results"
        class: "project-image"

  - title: CAD Model of Design
    content: |
          Below are images of the CAD model of my design done using Fusion360. My final handle dimensions had a lever arm of 26 inches (with an overall length of 26.713 in in to account for the length on the other side of the drive), a width of 0.6 inches, and a thickness of 0.25 inches. The drive itself had filleted corners of the specified 0.05 in radius, while the base of the drive was filleted with a 0.1 in radius so as to reduce stress concentrations at the handle.

    images:
      - path: "/assets/images/Torque_Wrench_1.png"
        alt: "CAD"
        class: "project-image"
      - path: "/assets/images/Torque_Wrench_2.png"
        alt: "CAD"
        class: "project-image"
      - path: "/assets/images/Torque_Wrench_3.png"
        alt: "CAD"
        class: "project-image"
      - path: "/assets/images/Torque_Wrench_4.png"
        alt: "CAD"
        class: "project-image"
      - path: "/assets/images/Torque_Wrench_5.png"
        alt: "CAD"
        class: "project-image"
      - path: "/assets/images/Torque_Wrench_6.png"
        alt: "CAD"
        class: "project-image"
      - path: "/assets/images/Torque_Wrench_7.png"
        alt: "CAD"
        class: "project-image"

  - title: FEM Analysis Results
    content: |
        Below are screenshots of my FEM Analysis done using Ansys. The maximum deflection seen in the design is 1.0514 in with a maximum normal stress in the handle of 39.501 ksi (neglecting the stress concentrations at the drive). Manually overwriting these values in my code shows that all deflection and safety factor criteria are still met when using the FEM results in the calculations. The maximum normal stress (anywhere) was calculated as 48.988 ksi, and it occured on the drive itself (on the corner above the fillet).

    images:
      - path: "/assets/images/TorqueWrench_FEMDeform1.png"
        alt: "FEM"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMDeform2.png"
        alt: "FEM"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMStress1.png"
        alt: "FEM"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMStress2.png"
        alt: "FEM"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMStress3.png"
        alt: "FEM"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMStress4.png"
        alt: "FEM"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMStress5.png"
        alt: "FEM"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMCheck.png"
        alt: "Check Results"
        class: "project-image"
     
  - title: Summary of Results (5.1.1 and 5.1.2)
    content: |
        The analytical calculations gave the maximum normal stress (anywhere) as 40.00 ksi and the deflection of the load point as 1.001 in (see the Analytical Calculations and Results tab for more info). The FEM calculations gave the maximum normal stress (anywhere) as 48.988 ksi and the deflection of the load point as 1.0514 in (see the FEM Analysis Results tab for more info). There is a percent difference of 20.20% between the maximum normal stresses and a percent difference of 4.91% between the load deflection values. While the point load deflection values are close in value to each other (closeness defined by a less than 5% difference), there is a significant difference between the maximum normal stresses (anywhere). This is because the maximum normal stresses on the FEM occur on the drive itself (in the corners above the fillet), which the analytical calculations do not take into account. We can probe the normal stress along the handle and find the maximum to be ~39.501 ksi, which compared to the analytical calculation has a low percent difference of 1.26%. The displacement values were close in value to each other since the analytical calculations and the FEM were both able to take into account the applied force, material properties, and design length with good accuracy.
    images:
      - path: "/assets/images/Torque_Wrench_Results.png"
        alt: "Hand Calculation Results"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMStress3.png"
        alt: "FEM"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMStress4.png"
        alt: "FEM"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMStress5.png"
        alt: "FEM"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_FEMDeform2.png"
        alt: "FEM"
        class: "project-image"
      
    
  - title: Summary of Design (5.2.1)
    content: |
    images:
      - path: "/assets/images/TorqueWrench_Sum_1.png"
        alt: "SUMMARY"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_Sum_2.png"
        alt: "SUMMARY"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_Sum_3.png"
        alt: "SUMMARY"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_Sum_4.png"
        alt: "SUMMARY"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_Sum_5.png"
        alt: "SUMMARY"
        class: "project-image"
      - path: "/assets/images/TorqueWrench_Sum_6.png"
        alt: "SUMMARY"
        class: "project-image"

  - title: Reflection (5.2.2)
    content: |
        1. What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?

        I would want to take into consideration user comfort when handling the torque wrench by rounding out the edges of the design handle (so there are no sharp corners) and adding in a well-secured handle cover that is made of softer material (that still provides enough friction for a good user grip on the handle) so that the user's hands do not get injured while using the tool. The handle could also be redesigned to be shaped into something more natural for a human hand to hold at the end of the handle so that the user is encouraged to maximize the lever arm and is comfortable when gripping the end of the handle. I would also like to account for the application of the torque wrench, specifically regarding the environment that it would be used in to see if there would be any kind of size constraint that would limit the dimensions of the design. Additionally, I would want to make the design as easy to manufacture as possible to keep selling costs down (to make the product more accessible), and this can be done by picking dimension sizes that match a standard machining stock size (for example, the handle thickness). I would also want to pick a material that is in abundant supply (to keep production going) and preferably local (to keep transportation of the raw material costs down).
    
        2. What additional information, knowledge, and skills would you need to acquire to fully design, cost, and manufacture such a torque wrench?

        In order to fully be able to design a torque wrench, I would first need to get hands-on experience using one so as to get a feel for what applications/scenarios it is used for. This would help me be able to design the tool so that it is convenient and comfortable for the user to work with. I would also need feedback from people who use torque wrenches on a daily basis to see what they would want in the tool. Additionally, I would need to learn more about how markets and economics work as well as how to operate a business in general. I would need to learn more about manufacturing as well to figure out what manufacturing techniques could be used to form the torque wrench geometry.

        3. How would you go about aquiring the requisite knowledge and skills and where might you find needed information.

        I would go about finding needed information by buying a couple of various torque wrenches that already exist on the market and test them out, seeing what works well and what doesn't in each of the designs. I would also want to survey people of professions that use a torque wrench frequently and get their input as to what will make their work easier. Additionally, I would take classes on business, economics, and marketing to gain a better understanding of how to run a business that makes products and is able to sell them for a profit. I would also want to take classes that go into manufacturing and learn about how products can be created to see what the best potential manufacturing technique is to form a whole production of torque wrenches.

        4. Why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

        I think that lifelong learning is essential for engineers because engineering is about innovation and creativity. We continuously come up with new ideas and keep on iterating on designs to make them better and better, which requires some out of the box thinking beyond what we've learned in school. Research progresses over time, and there are new frameworks, new models, new software that have been developed since a few decades ago, and the best solution to a problem may not necessarily be one that has been done before.

        I envision myself continuously learning throughout my career, especially since I am interested in robotics research (which is a relatively new field). My undergrad will give me a background in mechanical engineering, and I hope to do a master's program to continue my education and get more in-depth with topics related to robotics. At work, I hope to learn by doing: testing out new ideas, seeing where they succeed/fail, and improving upon them as time goes on.


---
