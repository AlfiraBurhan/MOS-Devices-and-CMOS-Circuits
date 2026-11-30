MOSFET Day 3 — educational simulation
All internal calculations use SI units. No measured data are used.
Constant m is a teaching approximation; channel-length modulation, DIBL,
quantum confinement, ballistic transport and mobility degradation are omitted.
The 30 nm results illustrate model trends, not process-qualified predictions.

Chosen velocity model (u=max(Vgs-Vt,0), a=(Esat/2)*L):
Id=mu*Cox*W/L*(u*v-m*v*v/2)/(1+v/a)
v=min(Vds,vs); vs=(2*u/m)/(1+sqrt(1+2*u/(m*a)))
Esat=2*vsat/mu; the rational law uses Ecrit=Esat/2=vsat/mu. These equations define this model together.
This phenomenological choice is not an unidentified textbook's exact model.
Long-L limit: Idsat=mu*Cox*W*u^2/(2*m*L).
Short-L mathematical limit: Idsat=W*Cox*vsat*u.
Weak inversion uses softplus overdrive; it reproduces the deep-subthreshold
slope at positive fixed drain bias, but is not a complete diffusion model.
Threshold extraction uses a linear fit from 1.0 to 1.3 V:
Vt = gate-axis intercept - m*Vds/2.
Subthreshold fit uses Vgs=-0.30 to -0.15 V.
Theoretical S at 300 K = 71.4317 mV/dec.
At L=10 um ratio=0.975755; exact equality is only asymptotic.
At L=1 mm ratio=0.999750, used for the long-channel check.
Conclusions:
1. Square-law saturation current scales as 1/L and overdrive squared.
2. Velocity saturation suppresses current increasingly as L decreases.
3. The short-L velocity model approaches linear overdrive scaling.
4. Extracted parameters check internal consistency, not experimental accuracy.
Background reference (general MOSFET/velocity saturation concepts):
https://web.ece.ucsb.edu/Faculty/rodwell/Classes/ece2c/notes/set_2_active_devices.pdf
