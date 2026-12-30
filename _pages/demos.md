---
layout: page
permalink: /demos/
title: Demos
description: Interactive visualizations and recorded demonstrations of research prototypes in reinforcement learning for aerospace systems.
nav: true
nav_order: 2.5
---

<style>
  .demo-card {
    position: relative;
    padding: 1.5rem;
    margin-bottom: 2rem;
    overflow: hidden;
    background: var(--global-card-bg-color, var(--global-bg-color));
    border: 1px solid var(--global-divider-color);
    border-radius: 0.75rem;
    box-shadow: 0 0.25rem 0.75rem rgba(0, 0, 0, 0.06);
  }

  .demo-card::before {
    position: absolute;
    top: 0;
    right: 0;
    left: 0;
    height: 3px;
    content: "";
    background: var(--global-theme-color);
  }

  .demo-card__eyebrow {
    margin: 0 0 0.35rem;
    color: var(--global-theme-color);
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.04em;
    text-transform: uppercase;
  }

  .demo-card > h2 {
    margin: 0 0 0.75rem;
    font-size: 1.35rem;
    line-height: 1.35;
  }

  .demo-card h3 {
    margin: 1.5rem 0 0.6rem;
    font-size: 1.05rem;
    font-weight: 600;
  }

  .demo-card p {
    line-height: 1.6;
  }

  .demo-card__tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    padding: 0;
    margin: 0 0 1.25rem;
    list-style: none;
  }

  .demo-card__tags > li {
    padding: 0.2rem 0.65rem;
    margin: 0;
    color: var(--global-text-color-light);
    font-size: 0.75rem;
    font-weight: 500;
    line-height: 1.4;
    border: 1px solid var(--global-divider-color);
    border-radius: 999px;
  }

  .demo-card__viewer {
    position: relative;
    min-height: 480px;
    overflow: hidden;
    background: #080b11;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.5rem;
    aspect-ratio: 16 / 10;
  }

  .demo-card__viewer iframe {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    border: 0;
  }

  .demo-card__viewer--video {
    min-height: 0;
    aspect-ratio: 16 / 9;
  }

  .demo-card__viewer video {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    background: #000;
    object-fit: contain;
  }

  .demo-card__caption {
    margin: 0.6rem 0 0;
    color: var(--global-text-color-light);
    font-size: 0.85rem;
  }

  .demo-card__actions {
    margin: 0.75rem 0 0;
  }

  .demo-card__table {
    width: 100%;
    margin: 0;
    font-size: 0.9rem;
    border-collapse: collapse;
  }

  .demo-card__table th,
  .demo-card__table td {
    padding: 0.45rem 0.75rem 0.45rem 0;
    text-align: left;
    vertical-align: top;
    border-bottom: 1px solid var(--global-divider-color);
  }

  .demo-card__table th {
    font-weight: 600;
    white-space: nowrap;
  }

  .demo-card__table thead th {
    color: var(--global-text-color-light);
    font-size: 0.75rem;
    letter-spacing: 0.04em;
    text-transform: uppercase;
  }

  .demo-card__table-wrap {
    overflow-x: auto;
  }

  .demo-card__note {
    margin: 1.25rem 0 0;
    color: var(--global-text-color-light);
    font-size: 0.8rem;
    font-style: italic;
  }

  @media (max-width: 640px) {
    .demo-card {
      padding: 1.1rem;
    }

    .demo-card__viewer {
      min-height: 0;
      aspect-ratio: 4 / 5;
    }

    .demo-card__viewer--video {
      aspect-ratio: 16 / 9;
    }
  }
</style>

<article class="demo-card" id="rl-uav-strike" aria-labelledby="rl-uav-strike-title">
  <p class="demo-card__eyebrow">Demo 1 &middot; Interactive 3D Replay &middot; Simulation</p>
  <h2 id="rl-uav-strike-title">Reinforcement Learning-Based Strike Mission of a Military UAV under Integrated Air-Defense Threats</h2>
  <ul class="demo-card__tags" aria-label="Keywords">
    <li>Reinforcement Learning</li>
    <li>Military UAV</li>
    <li>Precision Strike</li>
    <li>Threat-Aware Navigation</li>
    <li>Low-Altitude Flight</li>
  </ul>
  <div class="demo-card__viewer">
    <iframe
      src="{{ '/assets/demos/sortie-replay/' | relative_url }}"
      title="Interactive 3D replay of a reinforcement learning-based UAV strike mission"
      loading="lazy"
      allow="fullscreen"
      allowfullscreen
    ></iframe>
  </div>
  <p class="demo-card__caption">
    <strong>Figure 1.</strong> Interactive replay of a single evaluation episode (Scenario 9003). The flight path is colored by the instantaneous probability of
    detection, P(det), from cyan (low) to red (high), and the timeline strip marks the mission phases. Drag to rotate the view, press Ctrl and scroll to zoom,
    and switch to <em>Cockpit</em> for a first-person view.
  </p>
  <p class="demo-card__actions">
    <a href="{{ '/assets/demos/sortie-replay/' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener noreferrer">Open Full Screen</a>
  </p>
  <h3>Overview</h3>
  <p>
    This demonstration replays an evaluation episode of a reinforcement learning (RL) policy that autonomously flies a military unmanned aerial vehicle (UAV) from a
    launch point to a designated ground target. The mission takes place over procedurally generated terrain defended by an integrated air-defense network of
    surveillance radars, a surface-to-air missile (SAM) site, and electronic jammers, together with tall vertical obstacles. The trained actor network commands the
    UAV throughout the sortie, balancing progress toward the target against the adversary's probability of detection and radar track quality. The mission proceeds
    through ingress, midcourse, and terminal phases and concludes with a terminal dive onto the target.
  </p>
  <h3>Scenario Configuration</h3>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <tbody>
        <tr>
          <th scope="row">Terrain</th>
          <td>8 km &times; 8 km procedurally generated digital elevation model (110 &times; 110 grid; elevation &minus;30 to 390 m)</td>
        </tr>
        <tr>
          <th scope="row">Air-defense threats</th>
          <td>5 surveillance radars (coverage radius 2.8&ndash;3.0 km), 1 SAM site (engagement radius 0.66 km), 2 electronic jammers (0.77&ndash;1.38 km)</td>
        </tr>
        <tr>
          <th scope="row">Obstacles</th>
          <td>4 vertical obstacles, 145&ndash;219 m in height</td>
        </tr>
        <tr>
          <th scope="row">Mission</th>
          <td>Launch-to-target strike along a 9-waypoint reference route (8.4 km straight-line distance)</td>
        </tr>
        <tr>
          <th scope="row">Monitored states</th>
          <td>Airspeed, altitude above ground level (AGL), attitude, P(det), radar track quality, and mission phase</td>
        </tr>
      </tbody>
    </table>
  </div>
  <h3>Episode Results</h3>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <tbody>
        <tr>
          <th scope="row">Mission outcome</th>
          <td>Success</td>
        </tr>
        <tr>
          <th scope="row">Flight time / distance</th>
          <td>415 s / 9.35 km (1.12&times; the straight-line distance)</td>
        </tr>
        <tr>
          <th scope="row">Airspeed</th>
          <td>22.5 m/s on average (18.1&ndash;34.8 m/s)</td>
        </tr>
        <tr>
          <th scope="row">Altitude</th>
          <td>90 m AGL on average</td>
        </tr>
        <tr>
          <th scope="row">Radar exposure</th>
          <td>100% of the trajectory lies within the nominal coverage of at least one radar</td>
        </tr>
        <tr>
          <th scope="row">Probability of detection</th>
          <td>Mean 0.09, peak 0.87; P(det) &gt; 0.5 in only 1.7% of time steps</td>
        </tr>
        <tr>
          <th scope="row">SAM avoidance</th>
          <td>Closest approach 787 m, outside the 660 m engagement radius</td>
        </tr>
        <tr>
          <th scope="row">Terminal accuracy</th>
          <td>3.8 m horizontal miss distance</td>
        </tr>
      </tbody>
    </table>
  </div>
  <h3>Mission Phases</h3>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <thead>
        <tr>
          <th scope="col">Phase</th>
          <th scope="col">Time window</th>
          <th scope="col">Mean AGL</th>
          <th scope="col">Mean P(det)</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">Ingress</th>
          <td>0&ndash;43 s</td>
          <td>69 m</td>
          <td>0.02</td>
        </tr>
        <tr>
          <th scope="row">Midcourse</th>
          <td>44&ndash;362 s</td>
          <td>96 m</td>
          <td>0.10</td>
        </tr>
        <tr>
          <th scope="row">Terminal</th>
          <td>363&ndash;389 s</td>
          <td>76 m</td>
          <td>0.01</td>
        </tr>
        <tr>
          <th scope="row">Dive</th>
          <td>390&ndash;415 s</td>
          <td>72 m (descending to 10 m)</td>
          <td>0.15</td>
        </tr>
      </tbody>
    </table>
  </div>
  <p class="demo-card__note">The terrain, threat layout, and mission are synthetic and procedurally generated for simulation purposes.</p>
</article>

<article class="demo-card" id="rl-px4-guidance" aria-labelledby="rl-px4-guidance-title">
  <p class="demo-card__eyebrow">Demo 2 &middot; Flight Video &middot; Simulation</p>
  <h2 id="rl-px4-guidance-title">Reinforcement Learning-Based Guidance with PX4 for a Fixed-Wing UAV under Wind Disturbances</h2>
  <ul class="demo-card__tags" aria-label="Keywords">
    <li>Reinforcement Learning</li>
    <li>Fixed-Wing UAV</li>
    <li>PX4 Autopilot</li>
    <li>Hybrid Flight Control</li>
    <li>Wind Disturbance</li>
    <li>Autonomous Landing</li>
  </ul>
  <div class="demo-card__viewer demo-card__viewer--video">
    <video
      controls
      playsinline
      preload="metadata"
      poster="{{ '/assets/demos/rl-px4-guidance/poster.jpg' | relative_url }}"
      aria-label="Simulated flight of a fixed-wing UAV guided by a reinforcement learning policy with PX4 flight control, from handover to landing"
    >
      <source src="{{ '/assets/demos/rl-px4-guidance/flight.mp4' | relative_url }}" type="video/mp4" />
      Your browser cannot play this video. <a href="{{ '/assets/demos/rl-px4-guidance/flight.mp4' | relative_url }}">Download the MP4 file</a>.
    </video>
  </div>
  <p class="demo-card__caption">
    <strong>Figure 2.</strong> Simulated flight of one evaluation mission at the highest disturbance level, from the post-takeoff handover to
    touchdown, played at 5&times; speed. Left: chase view; top right: onboard camera; bottom right: top view with the planned route (dashed), waypoints
    WP1&ndash;WP5, and the flown path (blue). Pink columns mark wind vortices, the orange marker is the tracking point selected by the policy, and yellow rings
    mark the 20 m waypoint radius. The strip at the bottom shows the simulated altitude, airspeed, and cross-track error.
  </p>
  <p class="demo-card__actions">
    <a href="{{ '/assets/demos/rl-px4-guidance/flight.mp4' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener noreferrer">Open Video</a>
  </p>
  <h3>Overview</h3>
  <p>
    This demonstration shows a simulated mission of a small fixed-wing unmanned aerial vehicle (UAV), the Rascal 110, flown by a hybrid flight-control
    architecture. A reinforcement learning (RL) policy trained with soft actor-critic (SAC) provides guidance, while the PX4 autopilot performs state estimation
    and flight control. Every 0.2 s, the policy selects a look-ahead distance along the route, lateral and vertical offsets that define a tracking point, and a
    target airspeed; PX4 steers toward the tracking point in offboard mode while tracking the commanded airspeed. After PX4 completes an automatic runway takeoff,
    the policy takes over at 12 m altitude and guides the aircraft through five waypoints, the final approach, and the landing. The mission is flown at the highest
    disturbance level of the evaluation, which combines mean wind, turbulence, gusts, wind vortices, and sensor delays and errors. The unmodified PX4 firmware ran
    in lockstep with a JSBSim flight dynamics model, and the recorded states were replayed in NVIDIA Isaac Sim for rendering only.
  </p>
  <h3>Scenario Configuration</h3>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <tbody>
        <tr>
          <th scope="row">Aircraft</th>
          <td>Rascal 110 (2.8 m wingspan), JSBSim six-degree-of-freedom flight dynamics model at 250 Hz</td>
        </tr>
        <tr>
          <th scope="row">Flight control</th>
          <td>PX4 v1.14.4 in software-in-the-loop lockstep (4 ms step): state estimation and position, altitude, airspeed, attitude, and rate control</td>
        </tr>
        <tr>
          <th scope="row">Guidance policy</th>
          <td>
            SAC actor with two 256-unit hidden layers (78,856 parameters) at 5 Hz; look-ahead distance 30&ndash;150 m, lateral offset &plusmn;30 m, altitude offset
            &plusmn;12 m, airspeed command 16 &plusmn; 4 m/s (cruise) and 13.5 &plusmn; 2.5 m/s (landing)
          </td>
        </tr>
        <tr>
          <th scope="row">Mission</th>
          <td>
            PX4 automatic runway takeoff, handover at 12 m, five waypoints (WP1&ndash;WP5) at 23&ndash;76 m altitude, and a 432 m final approach at a 3.0&deg; glide
            angle to touchdown; 2.39 km planned route
          </td>
        </tr>
        <tr>
          <th scope="row">Wind and turbulence</th>
          <td>
            Mean wind 4.2 m/s at 6 m with a logarithmic profile (on final approach, 4.7 m/s headwind and 2.1 m/s crosswind components on average); Dryden
            turbulence with a 20 ft wind speed of 6.5 m/s; discrete 1-cosine gusts up to 4 m/s
          </td>
        </tr>
        <tr>
          <th scope="row">Vortices</th>
          <td>8 Lamb&ndash;Oseen vortices along the route (pink columns in the video)</td>
        </tr>
        <tr>
          <th scope="row">Sensor errors</th>
          <td>
            GNSS (10 Hz) delay up to 200 ms with bias and noise, barometric altitude bias, airspeed scale-factor error up to &plusmn;5%, inertial sensor noise, and
            loss of up to 1% of tracking-point messages
          </td>
        </tr>
        <tr>
          <th scope="row">Rendering</th>
          <td>Recorded states replayed in NVIDIA Isaac Sim over Esri World Imagery, with terrain elevation from AWS Terrain Tiles</td>
        </tr>
      </tbody>
    </table>
  </div>
  <h3>Episode Results</h3>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <tbody>
        <tr>
          <th scope="row">Mission outcome</th>
          <td>Success (touchdown within all landing limits)</td>
        </tr>
        <tr>
          <th scope="row">Flight time / distance</th>
          <td>149.8 s from handover to touchdown / 2.32 km flown</td>
        </tr>
        <tr>
          <th scope="row">Waypoints</th>
          <td>4 of 5 passed within the 20 m radius (mean closest approach 10.9 m); WP5, the start of the final approach, was passed at 21.8 m</td>
        </tr>
        <tr>
          <th scope="row">Cross-track error</th>
          <td>5.9 m root-mean-square, 23.5 m maximum</td>
        </tr>
        <tr>
          <th scope="row">Airspeed</th>
          <td>17.1 m/s on average (9.3&ndash;22.9 m/s)</td>
        </tr>
        <tr>
          <th scope="row">Maximum bank angle</th>
          <td>51.5&deg;</td>
        </tr>
        <tr>
          <th scope="row">Touchdown</th>
          <td>
            Lateral offset 1.3 m (limit 10 m), sink rate 1.4 m/s (limit 2 m/s), 7.4 m before the aim point (limits &minus;40 to +200 m), roll 1.7&deg; (limit
            15&deg;)
          </td>
        </tr>
        <tr>
          <th scope="row">Policy actions</th>
          <td>Median look-ahead distance 107 m (30&ndash;150 m), mean absolute lateral offset 11.9 m, mean absolute altitude offset 5.1 m</td>
        </tr>
      </tbody>
    </table>
  </div>
  <h3>Mission Phases</h3>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <thead>
        <tr>
          <th scope="col">Phase</th>
          <th scope="col">Time window</th>
          <th scope="col">Median look-ahead</th>
          <th scope="col">Mean airspeed</th>
          <th scope="col">RMS cross-track error</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">Climb-out (handover to WP1)</th>
          <td>0&ndash;18 s</td>
          <td>37 m</td>
          <td>16.7 m/s</td>
          <td>2.8 m</td>
        </tr>
        <tr>
          <th scope="row">Waypoint circuit (WP1 to WP5)</th>
          <td>18&ndash;111 s</td>
          <td>108 m</td>
          <td>17.5 m/s</td>
          <td>6.4 m</td>
        </tr>
        <tr>
          <th scope="row">Final approach and landing</th>
          <td>111&ndash;150 s</td>
          <td>121 m</td>
          <td>16.6 m/s</td>
          <td>5.8 m</td>
        </tr>
      </tbody>
    </table>
  </div>
  <h3>Evaluation Summary</h3>
  <p>The mission above is one example. Across 128 held-out missions at the same disturbance level, the landing success rates were as follows.</p>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <thead>
        <tr>
          <th scope="col">Method</th>
          <th scope="col">Landing success</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">RL guidance with PX4 (proposed)</th>
          <td>85% (95% confidence interval 78&ndash;90%)</td>
        </tr>
        <tr>
          <th scope="row">Fixed look-ahead, best of six distances (50 m)</th>
          <td>70%</td>
        </tr>
        <tr>
          <th scope="row">Fixed look-ahead, 60 m</th>
          <td>64%</td>
        </tr>
        <tr>
          <th scope="row">PX4 native mission mode</th>
          <td>63%</td>
        </tr>
      </tbody>
    </table>
  </div>
</article>

<article class="demo-card" id="uam-go-around" aria-labelledby="uam-go-around-title">
  <p class="demo-card__eyebrow">Demo 3 &middot; Flight Video &middot; Simulation</p>
  <h2 id="uam-go-around-title">AI-Based Situational Awareness and Go-Around Decisions for UAM Landing: Object Detection and Reinforcement Learning with PX4 and Isaac Sim</h2>
  <ul class="demo-card__tags" aria-label="Keywords">
    <li>Reinforcement Learning</li>
    <li>Urban Air Mobility</li>
    <li>Object Detection</li>
    <li>Situational Awareness</li>
    <li>Go-Around Decision</li>
    <li>PX4 Autopilot</li>
    <li>NVIDIA Isaac Sim</li>
  </ul>
  <div class="demo-card__viewer demo-card__viewer--video">
    <video
      controls
      playsinline
      preload="metadata"
      poster="{{ '/assets/demos/uam-go-around/poster.jpg' | relative_url }}"
      aria-label="Three simulated landing approaches of a quadrotor flown by a reinforcement learning policy with PX4: two go-arounds after an object enters the landing pad and one landing on a clear pad"
    >
      <source src="{{ '/assets/demos/uam-go-around/flight.mp4' | relative_url }}" type="video/mp4" />
      Your browser cannot play this video. <a href="{{ '/assets/demos/uam-go-around/flight.mp4' | relative_url }}">Download the MP4 file</a>.
    </video>
  </div>
  <p class="demo-card__caption">
    <strong>Figure 3.</strong> Three simulated approaches flown by the trained policy, played at 2&times; speed. Top left: onboard camera with the detector output
    (circle: detected pad, green when clear and red when occupied; squares: detected people and vehicles with their scores); bottom left: height and the
    probability that the pad is occupied; center: chase view; right: views from above the aircraft, from a fixed wide angle, and from the rooftop beside the pad.
    The onboard images are the frames the detector received during the flight, and the outside views were rendered afterwards from the recorded states. In
    Scenes 1 and 2, the video continues the climb for 4 s after the go-around is complete.
  </p>
  <p class="demo-card__actions">
    <a href="{{ '/assets/demos/uam-go-around/flight.mp4' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener noreferrer">Open Video</a>
  </p>
  <h3>Overview</h3>
  <p>
    This demonstration shows the final vertical descent onto a rooftop landing pad, where an urban air mobility (UAM) aircraft has only seconds to determine
    whether the pad is clear. A downward-facing camera feeds an object detector that estimates the pad position and its reliability and detects people, ground
    vehicles, and aircraft on the pad. A recursive filter and a short detection history summarize this evidence for a reinforcement learning (RL) policy trained
    with soft actor-critic (SAC), while the PX4 autopilot performs state estimation and flight control. Every 0.2 s, the policy corrects the vertical speed of a
    fixed approach law, so the aircraft can continue, slow down, hold altitude for another look, or climb away to go around. A go-around is complete once the
    aircraft has climbed 3 m above the lowest height it reached. In the first two scenes, an object enters the pad during the descent; in the third, the pad
    stays clear. PX4 ran in software-in-the-loop lockstep with a quadrotor model, and NVIDIA Isaac Sim rendered the camera images inside the loop.
  </p>
  <h3>Scenario Configuration</h3>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <tbody>
        <tr>
          <th scope="row">Aircraft</th>
          <td>Quadrotor model with rotor lag, aerodynamic drag, wind, and gusts at 250 Hz</td>
        </tr>
        <tr>
          <th scope="row">Flight control</th>
          <td>PX4 v1.14 in software-in-the-loop lockstep (4 ms step): state estimation and velocity, attitude, and rate control in offboard mode</td>
        </tr>
        <tr>
          <th scope="row">Camera</th>
          <td>Downward-facing, 640 &times; 640 pixels, 80&deg; horizontal field of view, rendered by NVIDIA Isaac Sim every 0.2 s</td>
        </tr>
        <tr>
          <th scope="row">Object detector</th>
          <td>
            Convolutional network with 4.3 million parameters trained on 24,000 rendered images; estimates the pad center and radius with two reliability measures
            and detects people, ground vehicles, and aircraft; only detections inside the detected pad count toward the probability that the pad is occupied
          </td>
        </tr>
        <tr>
          <th scope="row">Situational awareness</th>
          <td>
            Recursive filter for the pad position that weights each measurement by its reliability; smoothed occupancy probability and four features that
            summarize the detections of the last 2 s
          </td>
        </tr>
        <tr>
          <th scope="row">Decision policy</th>
          <td>
            SAC actor and two Q-networks, each with two 256-unit hidden layers, at 5 Hz with a 31-dimensional observation; correction to the vertical speed of a
            fixed approach law that steers toward the estimated pad center at up to 2 m/s and descends at 1.5 m/s above 6 m, 0.8 m/s down to 2 m, and 0.4 m/s
            below
          </td>
        </tr>
        <tr>
          <th scope="row">Approach</th>
          <td>
            Start 22&ndash;38 m above the pad and up to 7 m to the side; pad diameter 8&ndash;14 m; an object occupies the pad from the start or enters it at
            3&ndash;18 m; 70 s time limit
          </td>
        </tr>
        <tr>
          <th scope="row">Wind and GNSS errors</th>
          <td>
            Mean wind 0&ndash;8 m/s with gusts; slowly drifting horizontal GNSS bias with a standard deviation of 0.3&ndash;3.0 m, drawn per episode
          </td>
        </tr>
        <tr>
          <th scope="row">Visual conditions</th>
          <td>
            Time of day, weather, buildings, and textures vary across episodes; dense fog, heavy rain, near darkness, or motion blur in 35% of episodes
          </td>
        </tr>
        <tr>
          <th scope="row">Scenes shown</th>
          <td>
            Scene 1: dusk, clear sky, 11.4 m pad, start at 32.0 m, mean wind 0.7 m/s. Scene 2: daytime, clear sky, 8.9 m pad, start at 37.4 m, mean wind
            4.3 m/s. Scene 3: daytime, clear sky, 9.2 m pad, start at 29.4 m, mean wind 6.8 m/s. All three are demonstration episodes outside the test set.
          </td>
        </tr>
        <tr>
          <th scope="row">Rendering</th>
          <td>
            Camera images rendered by NVIDIA Isaac Sim inside the loop; outside views rendered afterwards from the recorded states, with more detailed buildings
            and sky
          </td>
        </tr>
      </tbody>
    </table>
  </div>
  <h3>Episode Results</h3>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <tbody>
        <tr>
          <th scope="row">Scene 1 outcome</th>
          <td>
            Correct go-around: two people entered the pad at 11.1 m; the descent stopped 1.0 s later at 9.9 m, and the go-around was complete at 12.9 m, 3.2 s
            after the entry
          </td>
        </tr>
        <tr>
          <th scope="row">Scene 2 outcome</th>
          <td>
            Correct go-around: a ground vehicle entered the pad at 10.1 m; the descent stopped 1.0 s later at 8.4 m, and the go-around was complete at 11.5 m,
            3.4 s after the entry
          </td>
        </tr>
        <tr>
          <th scope="row">Scene 3 outcome</th>
          <td>Success: touchdown 21.8 s after the start, 0.19 m from the pad center at a sink rate of 0.45 m/s</td>
        </tr>
        <tr>
          <th scope="row">Occupancy probability</th>
          <td>0.00 before each entry; 0.96 (Scene 1) and 0.98 (Scene 2) in the first frame after the entry; 0.00 throughout Scene 3</td>
        </tr>
        <tr>
          <th scope="row">Objects beside the pad</th>
          <td>Detected in all three scenes but not counted, because they lay outside the detected pad</td>
        </tr>
        <tr>
          <th scope="row">Pad detection</th>
          <td>Accepted in 86 of 86, 109 of 109, and 102 of 109 decision steps in Scenes 1, 2, and 3</td>
        </tr>
      </tbody>
    </table>
  </div>
  <h3>Mission Phases</h3>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <thead>
        <tr>
          <th scope="col">Phase (Scene 1)</th>
          <th scope="col">Time window</th>
          <th scope="col">Height</th>
          <th scope="col">Occupancy probability</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">Descent, pad clear</th>
          <td>0&ndash;13.8 s</td>
          <td>32.0 to 11.4 m</td>
          <td>0.00</td>
        </tr>
        <tr>
          <th scope="row">People on the pad, descent stopped</th>
          <td>14.0&ndash;15.0 s</td>
          <td>11.1 to 9.9 m</td>
          <td>0.91&ndash;0.96</td>
        </tr>
        <tr>
          <th scope="row">Go-around climb</th>
          <td>15.0&ndash;17.2 s</td>
          <td>9.9 to 12.9 m</td>
          <td>0.90&ndash;0.97</td>
        </tr>
      </tbody>
    </table>
  </div>
  <h3>Evaluation Summary</h3>
  <p>
    The scenes above are examples. Across 800 test episodes held out from training, in which the pad was occupied at the start of 30% of episodes and an object
    entered during the descent in 15%, the methods compared as follows. The threshold rule goes around when the occupancy probability exceeds a fixed threshold,
    and the range for the proposed method covers three policies trained with different random seeds. Occupied-pad landings are counted over the episodes in which
    the pad was occupied, and the other two rates over the episodes with a clear pad; a clear-pad landing counts when the touchdown is within half the pad radius
    of the center at a sink rate of at most 1 m/s.
  </p>
  <div class="demo-card__table-wrap">
    <table class="demo-card__table">
      <thead>
        <tr>
          <th scope="col">Method</th>
          <th scope="col">Occupied-pad landing</th>
          <th scope="col">Clear-pad landing</th>
          <th scope="col">Unnecessary go-around</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">RL policy with PX4 (proposed)</th>
          <td>4.1&ndash;5.5%</td>
          <td>93.8&ndash;96.7%</td>
          <td>0.0&ndash;0.7%</td>
        </tr>
        <tr>
          <th scope="row">Threshold rule (0.3)</th>
          <td>5.3%</td>
          <td>87.4%</td>
          <td>7.2%</td>
        </tr>
        <tr>
          <th scope="row">Threshold rule (0.5)</th>
          <td>6.1%</td>
          <td>91.7%</td>
          <td>2.6%</td>
        </tr>
        <tr>
          <th scope="row">Threshold rule (0.7)</th>
          <td>7.2%</td>
          <td>93.4%</td>
          <td>1.3%</td>
        </tr>
        <tr>
          <th scope="row">PX4 precision landing (no occupancy input)</th>
          <td>100%</td>
          <td>99.3%</td>
          <td>0.0%</td>
        </tr>
      </tbody>
    </table>
  </div>
</article>
