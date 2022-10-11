Welcome to the HybridizationWaveforms wiki!

# Questions
How to choose matching window? -- The angular velocity in matching window should not exceed 0.014 to avoid PN failure, and is recommended to include at least one precessing period to obtain accurate spin parameters.

What is the source of error? -- The error of precessing systems come from 2PN truncation of spin-asymmetric memory terms. And the dominate error
of spin-aligned systems also comes from the error of PN.

What is the required Cauchy level for NR waveforms? -- Level 2 is good enough for current PN accuracy.
# Source of error
![Poster_CompareWithError](https://user-images.githubusercontent.com/55944808/194223378-6d4a7e70-4903-4e39-8a8f-22b299287a7e.png)
For NR-PN alignments, we fixed PN parameters and BMS frames. For NR-NR alignments, map the lower lev waveforms to the BMS frame of higher lev waveforms.
## Precessing systems:
![error](https://user-images.githubusercontent.com/55944808/194223479-31df4306-9ed7-412e-9312-66b156e8f193.png)

The error comes from 2PN truncation of spin-asymmetric memory terms. For results in PN BMS frame, we set the m=0 modes to be zero in the corotating frame, and then find PN parameters using other modes. While in superrest frame, we use all modes to find PN parameters.
## Spin-aligned systems:
![hybridOptStart](https://user-images.githubusercontent.com/55944808/194978075-2343bfa0-aa7d-4cbc-bd45-1f1cf8278863.png)
For NR-PN alignments, we fixed PN parameters and BMS frames. For PN-PN comparison, we only optimize over PN parameters.

The error could come from difference between PN and NR, eccentricity of NR system, intrinsic error of CCE (compared with CCM), error of BMS frame mapping, or freedom from generalized BMS group.
# Improvement from PN parameters and BMS frame fixing
![Poster_BMSEx](https://user-images.githubusercontent.com/55944808/194223285-5c0dd1f6-a80c-4487-bfdf-a543a77396e3.png)

# BMS frame & PN parameters fixing convergence
![hybridOIter1](https://user-images.githubusercontent.com/55944808/194222261-0b0c946e-9b66-473a-9ad8-4a7f9957821d.png)
![hybridOIter2](https://user-images.githubusercontent.com/55944808/194222268-d86c12c1-55f8-4b2a-a766-e7c6ac940846.png)

# PN validity and choice of matching window
![hybridOptStart](https://user-images.githubusercontent.com/55944808/194222976-55356ce6-ff3c-427f-99ed-1e1d5db9a5ed.png)
![PNValidity](https://user-images.githubusercontent.com/55944808/194223166-78ce0f16-1170-48e2-ae0e-ac36070012d5.png)

# PN convergence tests
![hybridOPNOrder](https://user-images.githubusercontent.com/55944808/194221674-b29e13b7-9738-467e-aef2-7af91f2bc789.png)
![PN1](https://user-images.githubusercontent.com/55944808/194221861-1bef6d0d-c715-4af8-8bd6-334e5a8399f9.png)
![PN2](https://user-images.githubusercontent.com/55944808/194221900-2f7f0699-f4ea-4212-bdc0-6726a892516e.png)
The last figure is result for PN-NR alignment, the dotted lines are epsilon in longer comparison region.

# Test of optimizer
## 12D PN-PN alignment achieves machine epsilon.

## Shape of cost function
![qM](https://user-images.githubusercontent.com/55944808/194220946-db40ada9-3c03-4de4-8480-8cc8e458e9cc.png)
![hybridO_qrotz](https://user-images.githubusercontent.com/55944808/194221072-f28d59ac-73ab-4903-8caa-401a0e391be1.png)
![hybridO_qSpin](https://user-images.githubusercontent.com/55944808/194221079-aa0af925-3f21-4386-b830-7e1f96f92c6c.png)
![hybridO_qSpinAngle](https://user-images.githubusercontent.com/55944808/194221089-b12f9ab7-298b-4d97-8dd6-5175ffc93652.png)
![hybridO_qSpinNorm](https://user-images.githubusercontent.com/55944808/194221129-7d047200-c7e3-4523-8b2e-0946133b8b38.png)
![hybridO_qSpinz](https://user-images.githubusercontent.com/55944808/194221156-71154f62-0ab3-4b1d-8c36-6e89f4602774.png)
![hybridO_qTime](https://user-images.githubusercontent.com/55944808/194221165-090f9c14-95ff-4334-bae0-9f8ccc68b3c5.png)
![hybridO_spinrotAngel](https://user-images.githubusercontent.com/55944808/194221191-59d6a9ec-f801-429b-bff8-aa744c59d0dc.png)
![hybridO_SpinRotation](https://user-images.githubusercontent.com/55944808/194221220-39d0983a-b05c-4184-a6ff-d252edbd21d2.png)
![hybridO_SpinzTimeDiag](https://user-images.githubusercontent.com/55944808/194221264-f5313339-7666-48d2-b342-a636e1abada9.png)
![hybridO_spinzRotz](https://user-images.githubusercontent.com/55944808/194221283-14065819-8d83-4149-a7ff-92c235f459a9.png)
![hybridO_SpinTime](https://user-images.githubusercontent.com/55944808/194221298-bbd107bc-b5f0-49f6-858a-ff42bd7c3b22.png)

# Angular velocity oscillation in supperrest frame
![hybridCheckOmegaCCE](https://user-images.githubusercontent.com/55944808/194221589-d34eb7be-cefe-4ac0-aeb1-fb9491eff6be.png)

# Other tries
Particle swarms: slow, and the tolerance is high.

Least squares: slow because of narrow valley.

Use difference in chi, omega, amplitude as cost functions: not robust, fine tuning.