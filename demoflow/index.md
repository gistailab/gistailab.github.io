---
title: "DemoFlow: From One Demonstration to Unseen Interactions via 3D Flow"
---
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Source+Serif+4:opsz,wght@8..60,400;8..60,600&family=Noto+Sans:wght@400;600&display=swap">
<style>
.df-hero{display:flex;flex-wrap:wrap;gap:40px;align-items:flex-start;margin:24px 0 8px}
.df-left{flex:1 1 560px;min-width:0;container-type:inline-size}
.df-right{flex:0 1 360px;min-width:0}
.markdown-body h1.df-title{font-family:"Source Serif 4",Georgia,serif;font-weight:600;font-size:clamp(56px,10vw,112px);line-height:1;letter-spacing:.01em;color:#1b1f24;margin:0!important;border:0!important;padding:0!important}
.df-rule{width:150px;height:4px;margin:26px 0 22px;background:linear-gradient(90deg,#3b6fb6 0 50%,#c2416b 50% 100%);border-radius:2px}
.markdown-body p.df-sub{font-family:"Source Serif 4",Georgia,serif;font-weight:400;font-size:clamp(15px,2.1vw,30px);font-size:clamp(15px,3.3cqi,30px);line-height:1.25;color:#24292f;margin:0 0 26px;text-align:left;white-space:nowrap}
.df-hero,.df-hero p,.df-hero div{text-align:left}
.df-authors{font-family:"Noto Sans",Arial,sans-serif;font-size:17px;line-height:1.6;color:#24292f}
.df-aff{font-family:"Noto Sans",Arial,sans-serif;font-size:14px;line-height:1.6;color:#57606a;margin-top:4px}
.df-tldr{font-family:"Noto Sans",Arial,sans-serif;font-size:17px;line-height:1.6;color:#24292f;margin:22px 0 24px;max-width:62ch}
.df-tldr .k{font-size:12px;font-weight:600;letter-spacing:.12em;color:#3b6fb6;margin-right:10px}
.df-btns{display:flex;flex-wrap:wrap;gap:12px}
.df-btn{display:inline-flex;align-items:center;gap:8px;background:#1b1f24;color:#fff!important;border-radius:999px;padding:10px 22px;font-family:"Noto Sans",Arial,sans-serif;font-size:16px;text-decoration:none!important}
.df-btn:hover{background:#3b4048}
.df-right video{width:100%;display:block;border-radius:4px}
.df-cap{font-family:"Noto Sans",Arial,sans-serif;font-size:13px;color:#57606a;margin-top:8px;line-height:1.5}
.df-cap .b{color:#3b6fb6;font-weight:600}.df-cap .r{color:#c2416b;font-weight:600}
</style>
<div class="df-hero">
<div class="df-left">
<h1 class="df-title">DemoFlow</h1>
<div class="df-rule"></div>
<p class="df-sub">From One Demonstration to Unseen Interactions via 3D Flow</p>
<div class="df-authors"><span class="df-au">Sangjun Noh<sup>1,*</sup></span>,
<span class="df-au">Dongwoo Nam<sup>2,*</sup></span>,
<span class="df-au">Seunghyeok Hyun<sup>2</sup></span>,
<span class="df-au">Kangmin Kim<sup>2</sup></span>,
<span class="df-au">Kyoobin Lee<sup>2,†</sup></span></div>
<div class="df-aff"><div><sup>1</sup>Korea Institute of Science and Technology (KIST)</div><div><sup>2</sup>Gwangju Institute of Science and Technology (GIST)</div><div><sup>*</sup>Equal contribution</div><div><sup>†</sup>Corresponding author</div></div>
<p class="df-tldr"><span class="k">TL;DR</span><b>DemoFlow</b> edits the 3D flow of one demonstration into many new demonstrations, and a policy that reads its actions from only that flow handles placements, targets, and rope shapes it never saw.</p>
<div class="df-btns">
<a class="df-btn" href="#"><i class="bi bi-file-earmark-text-fill"></i> Paper</a>
<a class="df-btn" href="#"><i class="bi bi-journal-text"></i> arXiv</a>
<a class="df-btn" href="#"><i class="bi bi-play-fill"></i> Video</a>
<a class="df-btn" href="#"><i class="bi bi-github"></i> Code</a>
</div>
</div>
<div class="df-right">
<video autoplay muted loop playsinline poster="./assets/image/teaser_a.jpg"><source src="./assets/video/teaser_a.mp4" type="video/mp4"></video>
<div class="df-cap">One demonstration, edited: <span class="b">blue</span> = edited 3D flow, <span class="r">red</span> = edited action. The policy then succeeds on layouts it never saw.</div>
</div>
</div>
<br>
<center>
<!-- Main video: supplementary video, 720p preview, 4 min 55 s, no audio -->
<video width="100%" controls autoplay muted loop playsinline poster="./assets/image/supp_main.jpg">
<source src="./assets/video/supp_main.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>
</center>
<br>
<br>
<br>
<br>
# Abstract

Imitation learning enables robots to acquire manipulation skills from human demonstrations, but a policy tends to fail outside the scenes that its demonstrations cover, and demonstrating many object poses, targets, and states is costly. Demonstration augmentation reduces this cost by generating new demonstrations from a few. However, existing one-shot methods transform segmented objects with rigid poses, and deformable-object methods need a simulated state or an executed rollout for each new demonstration. Meanwhile, 3D flow, which describes where points in the scene will move, has been tracked to transfer behavior across embodiments or predicted to improve the action, but not edited to create demonstrations. In this work, we focus on one-shot imitation, which trains on one demonstration of a task, and present DemoFlow, to our knowledge the first to augment a demonstration by editing its point-wise 3D flow, which needs no object pose, and to show such augmentation beyond rigid placement on one articulated and one deformable task. Our key insight is that a 3D flow records only how points in the scene move, without assuming that they belong to one rigid body. Thus, point-wise edits that transform the points, their flow, and the hand trajectory consistently cover rigid placements, another drawer of the same cabinet, and another start shape of a rope, without simulating or rendering the edited demonstration. DemoFlow learns the scene part of these edits with a 3D flow generator and the action part with a reader that decodes the action from only the flow and the robot state. On 12 bimanual tasks of RLBench2, a single edited demonstration raises the average success rate from 21.1% to 73.1%, and the edits also help two tasks that need another drawer or item color at 25 demonstrations in a one-seed comparison.

<br>
<br>
<br>
<br>
# DemoFlow Pipeline

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <img src="./assets/image/paper_fig2.png" alt="DemoFlow pipeline" width="100%"/>
                </td>
            </tr>
        </tbody>
    </table>
</center>

Edits turn one demonstration into many (left), and a policy learns from them in two stages (right).

- **3D flow generator**: predicts where 200 anchor points of the scene will move, from the point cloud with DINOv2 features, the instruction, and the robot state. It learns the scene part of each edit.
- **Action reader**: reads the action from only that flow and the robot state. It never sees images or the instruction, and it learns the action part of each edit.

<br>
<br>
<br>
<br>
# Edit Skills

An edit skill changes a scene part (the points and their 3D flow) and an action part (the robot's hands) by the same rule. Each video shows a training label, not a policy rollout: dashed is the demonstration, blue the edited flow, red the edited action.

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/orbit_lift_tray.jpg">
            <source src="./assets/video/orbit_lift_tray.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em><strong>Pose edit</strong>: rigid objects, a new placement. Used on all 12 tasks.</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/orbit_hard.jpg">
            <source src="./assets/video/orbit_hard.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em><strong>Color edit</strong>: several objects, another target. +29.3 points on handover (hard).</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/orbit_drawer_top.jpg">
            <source src="./assets/video/orbit_drawer_top.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em><strong>Articulation edit</strong>: another drawer of the same cabinet. +39.3 points on put item in drawer.</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/orbit_rope.jpg">
            <source src="./assets/video/orbit_rope.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em><strong>Deformation edit</strong>: a new start shape of the rope. +11.3 points on straighten rope.</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>

<br>
<br>
<br>
<br>
# Edits of All 12 Tasks

One edited training sample per task. Arms are posed by inverse kinematics without physics.

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="90%" autoplay muted loop playsinline poster="./assets/image/all_tasks_edits.jpg">
            <source src="./assets/video/all_tasks_edits.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>
<br>
<br>
<br>
# Edit Range from a VLM

A VLM names the edit targets (a color or a drawer) and writes, as code, which edits make sense for each task, on top of geometric checks (IK reachability, camera visibility, table support). It runs once when the data is made, never at test time. On the same test scenes this range gives a mean success of 73.1%, similar to the 72.6% of a range from inverse kinematics.

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <img src="./assets/image/paper_fig5_range.jpg" alt="Edit range" width="100%"/>
                    <br><em>Top view of the first frame of each demonstration. Blue: the region the objects occupy when the scene moves within the training range. Red: two of the 50 test scenes.</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>
<br>
<br>
<br>
# Results in Simulation

## One edited demonstration generalizes across 12 tasks

Success rate (%) on 50 held-out scenes per task of RLBench2, mean over three seeds. Both rows train the same policy from the same demonstration.

| Method | Push box | Push buttons | Lift tray | Pick laptop | Lift ball | Handover (easy) | Handover (hard) | Put item in drawer | Sweep to dustpan | Bottle in fridge | Pick plate | Straighten rope | **Mean** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 demo | 63.3 | 28.7 | 35.3 | 10.0 | 48.7 | 2.7 | 0.0 | 7.3 | 4.7 | 2.0 | 37.3 | 13.3 | 21.1 |
| 1 demo + edits (DemoFlow) | **96.7** | **98.0** | **98.7** | **83.3** | **77.3** | **70.7** | **62.0** | **67.3** | **46.0** | **38.7** | **83.3** | **55.3** | **73.1** |

<br>

## Layouts it never saw

Policy rollouts on large rotations and translations of the source scene, up to 30° and 20 cm. Successful runs shown.

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="90%" autoplay muted loop playsinline poster="./assets/image/unseen_all.jpg">
            <source src="./assets/video/unseen_all.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

## Same test scene, with and without edits

Left: policy trained on 1 demo. Right: 1 demo + edits (DemoFlow). Same unseen scene, same camera.

- **Push box** (scene 1: θ -29.3°, Δx -18.1 cm, Δy -19.3 cm, "push the box to the red area")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_box_base.jpg">
            <source src="./assets/video/roll_box_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_box_edit.jpg">
            <source src="./assets/video/roll_box_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Push buttons** (scene 4: θ -22.7°, Δx -19.4 cm, Δy +19.9 cm, "push the magenta and the yellow buttons")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_buttons_base.jpg">
            <source src="./assets/video/roll_buttons_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_buttons_edit.jpg">
            <source src="./assets/video/roll_buttons_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Lift tray** (scene 1: θ +28.8°, Δx -18.7 cm, Δy +6.4 cm, "Lift the tray")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_lift_tray_base.jpg">
            <source src="./assets/video/roll_lift_tray_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_lift_tray_edit.jpg">
            <source src="./assets/video/roll_lift_tray_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Pick laptop** (scene 3: θ +22.2°, Δx -17.2 cm, Δy -16.4 cm, "pick up the laptop")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_laptop_base.jpg">
            <source src="./assets/video/roll_laptop_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_laptop_edit.jpg">
            <source src="./assets/video/roll_laptop_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Lift ball** (scene 4: θ +27.8°, Δx +18.9 cm, Δy -8.0 cm, "Lift the ball")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_ball_base.jpg">
            <source src="./assets/video/roll_ball_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: success</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_ball_edit.jpg">
            <source src="./assets/video/roll_ball_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Handover (easy)** (scene 2: θ -27.0°, Δx +9.2 cm, Δy -17.2 cm, "bring me the item")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_easy_base.jpg">
            <source src="./assets/video/roll_easy_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_easy_edit.jpg">
            <source src="./assets/video/roll_easy_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Handover (hard)** (scene 25: θ -15.0°, Δx +6.0 cm, Δy -6.8 cm, "bring me the yellow item")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_hard_base.jpg">
            <source src="./assets/video/roll_hard_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_hard_edit.jpg">
            <source src="./assets/video/roll_hard_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Put item in drawer** (scene 27: θ +29.1°, Δx +3.7 cm, Δy -14.4 cm, "put the item in the top drawer")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_drawer_base.jpg">
            <source src="./assets/video/roll_drawer_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_drawer_edit.jpg">
            <source src="./assets/video/roll_drawer_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Sweep to dustpan** (scene 43: θ +21.8°, Δx +9.6 cm, Δy +3.7 cm, "sweep dirt to dustpan")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_dustpan_base.jpg">
            <source src="./assets/video/roll_dustpan_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_dustpan_edit.jpg">
            <source src="./assets/video/roll_dustpan_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Bottle in fridge** (scene 45: θ -24.0°, Δx +5.0 cm, Δy -7.1 cm, "put bottle in fridge")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_fridge_base.jpg">
            <source src="./assets/video/roll_fridge_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_fridge_edit.jpg">
            <source src="./assets/video/roll_fridge_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Pick plate** (scene 1: θ +26.1°, Δx +20.0 cm, Δy -8.3 cm, "pick up the plate")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_plate_base.jpg">
            <source src="./assets/video/roll_plate_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_plate_edit.jpg">
            <source src="./assets/video/roll_plate_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

- **Straighten rope** (scene 22: θ +18.3°, Δx -11.7 cm, Δy +10.0 cm, "straighten rope")

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_rope_base.jpg">
            <source src="./assets/video/roll_rope_base.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo: failed</em>
                </td>
                <td style="border: none;" width="50%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/roll_rope_edit.jpg">
            <source src="./assets/video/roll_rope_edit.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>1 demo + edits: success</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

## Edits versus more demonstrations

One edited demonstration matches 25 unedited ones on the mean of five tasks (success %, seed 0, 50 scenes).

| Task | No edits, 1 / 10 / 25 demos | With edits, 1 / 10 / 25 demos |
|---|:---:|:---:|
| Lift tray | 24 / 92 / 94 | 96 / 100 / 92 |
| Pick laptop | 6 / 72 / 88 | 82 / 82 / 86 |
| Put item in drawer | 6 / 14 / 50 | 70 / 42 / 74 |
| Handover (hard) | 0 / 46 / 66 | 56 / 90 / 88 |
| Bottle in fridge | 2 / 40 / 52 | 46 / 52 / 70 |
| **Mean** | 7.6 / 52.8 / **70.0** | **70.0** / 73.2 / 82.0 |

<br>
<br>
<br>
<br>
# Why 3D Flow: the Action Follows the Flow

The action reader sees only the flow and the robot state, so replacing the flow changes its action. PPI also reads the full observation features, so its action can ignore a rotated flow.

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="90%" autoplay muted loop playsinline poster="./assets/image/duel_dustpan.jpg">
            <source src="./assets/video/duel_dustpan.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>Sweep to dustpan, same test episode, flow rotated by 15° at every query. DemoFlow closes its right hand 13.2 cm away, along the rotated flow; PPI closes within 0.2 cm of where it did before. Over 20 episodes the follow ratio of the executed motion is 0.98 against −0.00.</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>

One policy call takes **105 ms**, against 44–49 s for PPI's 1000 DDPM steps (>400× faster, similar parameter count: 52.7 M vs 49.2 M).

<br>
<br>
<br>
<br>
# Real World

Four tasks on two Franka arms, 25 trials per policy on test scenes (Tab. 5). One edited demonstration reaches 71% on average, against 35% for 25 unedited demonstrations and 26% for PPI with 50 demonstrations.

| Task | DemoFlow, 1 demo + edits | DemoFlow, 25 demos, no edits | PPI, 50 demos |
|---|:---:|:---:|:---:|
| Put item in drawer | **88** | 44 | 28 |
| Disassemble Lego | **60** | 16 | 48 |
| Hang cable | **64** | 44 | 20 |
| Insert plate | **72** | 36 | 8 |
| **Mean** | **71** | 35 | 26 |

For each task: the single demonstration and four edits generated from it for training (training labels, not rollouts), then one logged trial per policy on the same test scene, chosen where DemoFlow succeeds. People are blurred.

## Put item in drawer

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/real_drawer_aug.jpg">
            <source src="./assets/video/real_drawer_aug.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>One demonstration and its edits</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/real_drawer_T13.jpg">
            <source src="./assets/video/real_drawer_T13.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>Test scene T13: DemoFlow (1 demo + edits) vs DemoFlow (25 demos) vs PPI (50 demos)</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

## Disassemble Lego

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/real_lego_aug.jpg">
            <source src="./assets/video/real_lego_aug.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>One demonstration and its edits</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/real_lego_T17.jpg">
            <source src="./assets/video/real_lego_T17.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>Test scene T17: DemoFlow (1 demo + edits) vs DemoFlow (25 demos) vs PPI (50 demos)</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

## Hang cable

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/real_ring_aug.jpg">
            <source src="./assets/video/real_ring_aug.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>One demonstration and its edits</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/real_ring_T22.jpg">
            <source src="./assets/video/real_ring_T22.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>Test scene T22: DemoFlow (1 demo + edits) vs DemoFlow (25 demos) vs PPI (50 demos)</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

## Insert plate

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/real_plate_aug.jpg">
            <source src="./assets/video/real_plate_aug.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>One demonstration and its edits</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

<center>
    <table style="border: none; display: initial;">
        <tbody>
            <tr style="border: none;">
                <td style="border: none;" width="100%">
                    <video width="100%" autoplay muted loop playsinline poster="./assets/image/real_plate_T08.jpg">
            <source src="./assets/video/real_plate_T08.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
                    <br><em>Test scene T08: DemoFlow (1 demo + edits) vs DemoFlow (25 demos) vs PPI (50 demos)</em>
                </td>
            </tr>
        </tbody>
    </table>
</center>
<br>

<br>
<br>
<br>
<br>
# Citation
```
@misc{demoflow2027,
    title={DemoFlow: From One Demonstration to Unseen Interactions via 3D Flow},
    author={Noh, Sangjun and Nam, Dongwoo and Hyun, Seunghyeok and Kim, Kangmin and Lee, Kyoobin},
    year={2027},
    note={Citation to be added with the arXiv version}
}
```
<br>
<br>
<br>
<br>
# Acknowledgements

<!-- TODO: funding text -->
To be added.

<br>
<br>
<br>
<br>
# Author Contacts

<center>
Contact email to get more information on this project<br>
</center>
<center>
<img src="./assets/image/GIST-AILAB.png" alt="GIST-AILAB Logo" style="margin: 10px 20px 10px 0px;" width="40%"/>
<br>
</center>
<br>
<br>
<center>
    [ Address : Dasan Building (C9) 204/206 & Central Research Facilities (C11) 403, <br>
    123 Cheomdangwagi-ro, Buk-gu, Gwangju, 61005, Korea ]
</center>
<br>
<br>
<footer class="footer">
  <div class="container">
    <div class="content has-text-centered">
      <center>
        <a class="external-link" href="https://github.com/keunhong" disabled>website format
            <i class="fab fa-github"></i>
        </a>
      </center>
    </div>
    <div class="columns is-centered">
      <div class="column is-8">
        <div class="content">
          <center>
          <p>
            This website format is licensed under <br>
            a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
          </p>
          </center>
        </div>
      </div>
    </div>
  </div>
</footer>
