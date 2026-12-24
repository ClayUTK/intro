---
layout: archive
#title: "Projects"
permalink: /projects/
author_profile: true
---
 
{% include base_path %}
 
# 1. FNET/GridEye Power System Monitoring (UTK & ORNL)
* Led the development, deployment, and maintenance of hundreds of PMUs across the U.S. and internationally under the supervision of Dr. Yilu Liu, using FnetServer and OpenPDC.
* Worked across PMU and waveform measurement hardware, including PCB design and manufacturing, ADC sampling, GPS/PPS timing, and IEEE C37.118-compliant data transmission.
* Upgraded and implemented real-time frequency and synchrophasor estimation algorithms.
* Used LLM APIs to build a device-management web portal (unit metadata, ticketing, status dashboard, data-quality checks) and an automated email assistant for support workflows.
* Evaluated P-class and M-class PMUs for 0.1–30 Hz oscillation detection.

# 2. Pulsar Signal-based High-Precision Timing Source
* Developed an FPGA pipeline in Simulink to process high-rate ADC samples in real time and stream data over a 10-GbE interface with PF_RING, using Python and C++.
* Developed polyphase filter bank, folding, and period estimation algorithms to extract the pulsar period, generate a PPS synchronized to GPS, and distribute timing via White Rabbit.

# 3. Key Technologies of Digital Power Grid
* Collaborated with China Southern Power Grid to develop edge-computing devices for distribution grids, including containerized data compression and local voltage-control apps.
* Designed and implemented real-time PMU data compression algorithms achieving high accuracy and high compression ratio for large-scale data transmission and storage.
