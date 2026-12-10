**Design and Stress Analysis of a Wastebin for the NAF Base
**
Course: Computer-Aided Manufacturing (CAD/CAM) — MCT 403
Institution: Air Force Institute of Technology (AFIT), Kaduna — Department of Mechatronics Engineering
Course Lecturer: Dr. Gideon Japhet Chinemerem
Project Group: Group G
Lead Designer & Simulation Author: Ogundele Boluwatife Joseph (U23MTE1072)
Date: December 10, 2026

📋 Project Overview

This repository contains the 3D CAD models, Finite Element Analysis (FEA) simulation files, and comprehensive engineering report for the Design and Stress Analysis of a Polymeric Wastebin intended for deployment at the Nigerian Air Force (NAF) Base.
Using SOLIDWORKS 2024 Premium SP1.0 (SimulationXpress), the wastebin body was evaluated under a worst-case static refuse load of 30.0 kg (294.3 N) to verify structural integrity, elastic stiffness, Factor of Safety (FOS), and Design for Manufacturability (DFM) for thermoplastic injection molding.

🛠️ Technical Specifications & Simulation Setup


Parameter	Specification
CAD Assembly File
	Waste bin Assem1_cam_assignment
Evaluated Part File
	Wastebin_Body_Design_cam_assignment.SLDPRT
Simulation Software
	SOLIDWORKS 2024 Premium SP1.0 (SimulationXpress)
Assigned Material
	High-Density Polyethylene (HDPE — Custom Plastic)
Material Yield Strength (\(\sigma _{y}\))
	22.0 MPa (2.20e+07 N/m²)
Ultimate Tensile Strength (\(\sigma _{uts}\))
	30.0 MPa (3.00e+07 N/m²)
Material Density (ρ)
	1,020 kg/m³
Component Mass & Volume
	0.810 kg (810.02 g) | 794.14 cm³
Applied Load (Force-3)
	294.3 N (~30.0 kgf) uniform normal downward force on interior floor
Boundary Condition (Fixed-3)
	Fixed Geometry (Ux = Uy = Uz = 0) on 2 exterior bottom base faces
Mesh Discretization
	Second-order parabolic tetrahedral solid mesh (22,405 nodes, 11,578 elements, 0.00% distorted)


📊 Key FEA Results & Verification

The linear static structural study confirms that the wastebin body is unconditionally safe against static yielding, transferring the applied floor load primarily via direct through-thickness compression:

Key Performance Indicator (KPI)	Computed Value	Critical Node	Status
Maximum von Mises Stress (\(\sigma _{v,\max }\))
	3.769e+03 N/m² (0.003769 MPa)	Node 3326	✅ PASS (0.017% of yield limit)
Minimum von Mises Stress (\(\sigma _{v,\min }\))
	0.3534 N/m² (0.3534 Pa)	Node 20761	✅ PASS
Max Resultant Displacement (URES)
	8.186e-05 mm (0.0819 µm)	Node 13063	✅ PASS (Sub-micrometer deflection)
Minimum Factor of Safety (FOS_min)
	5,836.58 (5.837e+03)	Node 3326	✅ PASS (Exceeds FOS ≥ 2.0 target)
Maximum Factor of Safety (FOS_max)
	6.225e+07	Node 20761	✅ PASS


🏭 CAM & Design for Manufacturability (DFM) Insights

• Wall-Thickness Optimization: With a minimum FOS of 5,836.58, nominal wall thickness can be parametrically reduced by 25%–40% (targeting FOS ≥ 3.0–5.0), saving 0.20–0.32 kg of HDPE resin per unit and cutting injection mold cooling cycle times by up to 50%.
• Draft & Fillets: Incorporated positive draft angles (1.5°–2.0°) and tangential corner fillets (Fillet1–Fillet3) to prevent stress risers and ensure smooth ejection from deep-draw steel molds.
• Future Load Cases: Recommended supplementary validation includes rim-lifting tension, lateral hydrostatic waste pressure, top-rim stacking compression, and 1.0 m dynamic drop impact testing.

👥 Group G Contributors (MCT 403)

• OGUNDELE Boluwatife Joseph — U23MTE1072 (Lead Designer & Author)
• OLADIGBOLU Ahmed-Selim Opeyemi — U23MTE1068
• AYINDE Ammar Olamide — U23MTE1069
• HASSAN Josiah Yamai — U23MTE1070
• SAMSON Emmanuel Zidyab — U23MTE1071
• HASSAN Abdulsamad — U23MTE1073
• MUHAMMED Yusuf Baba — U24MTE2001
• YOHANNA Peter K. — U24MTE2002
• OKPALA Gabriel Feranmi — U24MTE2004
• ACHIR Nguuma — U24MTE2005
• VELJI Ishaya — U22MTE1055
• JOHN-AGATE Alfred Adaka — U22MTE1059
• IHEJIRIKA Christopher — U22MTE1053
