# 💧 Booster Pump (Rotoplas 1/4 HP) — Installed First, Analyzed After

> 🛠️ **I still need a lot of practice soldering**, and even though it was installed first and analyzed after, **look at the result**.

Technical documentation for a residential project with **minimal upfront planning** (base materials list and tablet sketch for shopping), field execution prioritizing maintainability, and **post-install as-built auditing**.

## 🔄 Actual Project Sequence

* 📝 **Pre-planning (brief):** Tablet sketch and shopping-oriented prep to map cuts, **bypass**, and valves.
* 🔧 **Field execution:** Mounting the **1/4 HP booster pump**, **CPVC**, **union nuts**, ball valves, and transition to **copper** (acknowledging that **soldering isn't my strong suit**).
* 📐 **As-built analysis & reconciliation:** Comparing the final result against the sketch and ordering flow logic.
* 🤖 **AI-assisted digital twin:** Designing an interactive HTML twin (`index.html`) that models the booster pump and its internal **VFD** behavior.

## 📸 Visual Evidence

| Stage | File | Focus |
| :--- | :--- | :--- |
| 🏚️ **Initial state** | ![Initial state](before.jpg) | Water installation without a booster pump |
| ✏️ **Planning sketch** |![Planning sketch](sketch.jpg) | Quick tablet diagram for buying and orientation |
| ⚙️ **Completed install** | ![Completed install](result.jpg) | Physical assembly with serviceable unions and copper transition |
| 🗺️ **As-Built Diagram** | ![Built Diagram](diagram.jpg) | Final reconciliation of components and flow direction |

## 🖥️ Digital Twin Preview

![Interactive Digital Twin Preview](twin.png)

> 🔗 **[Open the interactive Digital Twin](https://gerardoJl.github.io/home-water-pump-twin/)**

Built as a lightweight, self-contained HTML simulator (`index.html`), this **digital twin** models the real-world behavior of the **1/4 HP booster pump** and its internal **VFD (Variable Frequency Drive)**. It lets you explore how the hydraulic setup and bypass valves interact, visualize system response, and understand what happens under the hood without having to tear open the piping or risk an actual leak.

## 🧮 Core Mathematical Models

To make the digital twin behave realistically, the simulator couples basic **fluid mechanics** with **VFD (Variable Frequency Drive) pump control laws**:

* **Pump Affinity Laws (VFD Speed Scaling):** Models how flow rate ($Q$), head/pressure ($H$), and shaft power ($P$) scale with the rotational speed ratio ($\frac{N_2}{N_1}$):
  $$\frac{Q_2}{Q_1} = \frac{N_2}{N_1}, \qquad \frac{H_2}{H_1} = \left(\frac{N_2}{N_1}\right)^2, \qquad \frac{P_2}{P_1} = \left(\frac{N_2}{N_1}\right)^3$$
* **Bernoulli & Static Head Equation:** Relates elevation difference between the rooftop tank and the point of use ($\Delta z$), pressure head, and velocity head:
  $$H_{\text{total}} = \Delta z + \frac{\Delta P}{\rho g} + h_f$$
* **Pipe Friction Losses (Darcy–Weisbach):** Approximates pressure drops across the CPVC/copper runs, elbows, tees, and valves:
  $$h_f = f \cdot \frac{L}{D} \cdot \frac{v^2}{2g}$$
* **Mass Conservation (Flow Continuity):** Ensures flow balances cleanly across the main pump line and the bypass branch:
  $$Q_{\text{in}} = Q_{\text{pump}} + Q_{\text{bypass}}$$
* **Closed-Loop Pressure Control (PID-like VFD Response):** Adjusts motor frequency $u(t)$ dynamically to keep discharge pressure near the setpoint $P_{\text{sp}}$ as household demand changes:
  $$e(t) = P_{\text{sp}} - P(t), \qquad u(t) = K_p e(t) + K_i \int e(t)\,dt + K_d \frac{de(t)}{dt}$$

## 🚀 Final Thoughts

What started as a simple residential upgrade turned into a surprisingly rewarding end-to-end engineering exercise. **Digital twins** aren't just for massive industrial plants or mining operations—even at home, modeling a physical system helps you **debug faster, document better, and actually understand what you installed** long after the glue dries.

If you have a weekend project sitting around at home—whether it's plumbing, electrical, solar, or a small automation setup—I strongly encourage you to give it a shot. You don't need to be a master welder or get everything perfect on paper before you start. **Sketch it, build it, analyze it, and document it.** You'll be surprised by how much you learn (and how cool the final result looks).
