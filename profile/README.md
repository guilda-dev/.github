<div align="center">

<h2>GUILDA: Grid &amp; Utility Infrastructure Linkage Dynamics Analyzer</h2>

<p>A MATLAB power-system simulator for students and researchers in systems and control.</p>

<table>
  <tr>
    <td align="center" width="280">
      <a href="https://github.com/guilda-dev/guilda"><img src="https://raw.githubusercontent.com/guilda-dev/.github/main/profile/images/guilda-icon.png" width="140" height="140" alt="GUILDA"></a>
      <br><br>
      <a href="https://github.com/guilda-dev/guilda"><b>guilda</b></a>
      <br>
      <sub>The simulator itself (MIT License)</sub>
    </td>
    <td align="center" width="280">
      <a href="https://github.com/guilda-dev/textbook"><img src="https://raw.githubusercontent.com/guilda-dev/.github/main/profile/images/textbook-icon.svg" width="140" height="140" alt="Textbook"></a>
      <br><br>
      <a href="https://github.com/guilda-dev/textbook"><b>textbook</b></a>
      <br>
      <sub>Sample code of the textbook that uses GUILDA</sub>
    </td>
  </tr>
</table>

<a href="https://guilda-dev.github.io/guilda-doc/"><img src="https://img.shields.io/badge/Documentation-guilda--doc-0059A7?style=for-the-badge" alt="Documentation"></a>
<a href="https://matlab.mathworks.com/open/github/v1?repo=guilda-dev/guilda"><img src="https://img.shields.io/badge/Open_in-MATLAB_Online-D9E021?style=for-the-badge&labelColor=0059A7" alt="Open in MATLAB Online"></a>
<a href="https://github.com/guilda-dev/guilda/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-555555?style=for-the-badge" alt="MIT License"></a>

<br><br>

<img src="https://raw.githubusercontent.com/guilda-dev/.github/main/profile/images/guilda-demo.gif" width="800" alt="A fault on the IEEE 14-bus system: bus voltages on the network diagram and generator frequencies over time">

<sub>Time-domain simulation of a fault: bus voltages drawn on the network, and the frequency deviations of the generators.</sub>

</div>

## What you can do

|  |  |
|---|---|
| 🧩 **Standard and custom models**<br>IEEE 9-, 14-, 39- and 68-bus systems, IEEJ EAST10/30 and WEST10/30 models, or a network of your own built from buses, branches and components. | ⏱️ **Time-domain simulation**<br>Responses to faults, load and input changes, and initial-value perturbations. |
| 📐 **Linearization**<br>`Eẋ = Ax + Bu`, `y = Cx + Du` around an operating point, with named states, inputs and outputs, for small-signal stability. | 📈 **Continuation and optimal power flow**<br>Nose (PV) curves for voltage stability, and OPF on the same network. |
| 🎛️ **Controller design**<br>Design controllers in MATLAB scripts (e.g. LQR), attach them as local or global controllers, and evaluate them. | 🎞️ **Visualization**<br>Network graphs and animations whose heights and colours follow the response. |

## Textbook

The repository **textbook** holds the sample code of
「電力系統のシステム制御工学 ―システム数理とMATLABシミュレーション―」
(T. Ishizaki (ed.), Corona Publishing, 2022, in Japanese), which explains power systems in the language of systems and control,
and scripts that draw its figures with GUILDA.

---

<div align="center">
<sub>GUILDA is developed by the <a href="https://lim.ishizaki-lab.jp">Ishizaki Laboratory</a>, Institute of Science Tokyo.</sub>
</div>
