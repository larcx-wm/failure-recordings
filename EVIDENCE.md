# What was found: Failure recordings

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Taken.

## Signs anyone wants it
The technical need is well documented: CureWM (https://arxiv.org/abs/2610.09134), WorldReforge (https://arxiv.org/abs/2611.33925) and FACT (https://arxiv.org/abs/2608.10232) all report that world models trained mostly on successes mispredict bad actions. A data survey lists failure and recovery data as an open challenge (https://arxiv.org/abs/2607.24744). On the buying side, Aktoria claims six figures of contracted revenue a week (https://finance.yahoo.com/technology/ai/articles/robots-fail-time-startup-just-235319414.html), but that is its own figure and covers all its robot data. I found no world-model team publicly buying failure recordings.

## Who might pay
Teams that use a world model to test or plan robot actions, and robot model companies. The second group is the one already paying.

## What the second check changed
The status holds, but the first answer missed driving, the closest case. NATIX has published a small set of safety-critical events with brake state and other vehicle signals, and separately says it sold driving data to a world-model lab. Nexar, now part of Empiric Earth, trained a V-JEPA-style model on about 110,000 hours of its own dashcam video and advertises footage of chosen rare events. I lowered the promise from 3 to 2 for two concrete reasons. First, CureWM's own result counts against buying ordinary failure recordings: replays of a team's own successful runs, altered to fail, separated success from failure far better than freshly collected failures (0.124 against 0.014). Second, cheap substitutes keep appearing: AgiBot's open robot set keeps and labels failed runs, and FailureGen creates new failure videos from a few real ones. The technical need itself is real, and WorldFailBench adds more proof of it.

## Closest matches
- [AgiBot AGIB-72](https://www.agibot.com/news/newsroom/agibot-releases-open-source-dataset-agib-72) (company, same): Yes, for free: AgiBot gives away real-robot recordings that deliberately include missed grasps, collisions, drops and splashes, and names world models as a use. Aktoria and Roborax also sell robot failure recordings for robot models in general.
- [NATIX Safety Critical Driving Events Dataset](https://huggingface.co/datasets/natix-network-org/natix-safety-critical-driving-events-dataset) (company, near): Releases 32 minutes of real driving with 45 risky moments detected from vehicle signals, matched to video, brake state and precise position; the licence is non-commercial, and the page does not name world models.
- [Empiric Earth (formerly Nexar), BADAS 3.0](https://arxiv.org/abs/2611.26294) (company, near): Builds a driving model on a base trained with the V-JEPA method on about 110,000 hours of its own dashcam video, and adds a test made of real collisions and near-misses.
- [Nexar driving data](https://data.getnexar.com/) (company, near): Offers real driving video for training self-driving models and says it will target and deliver the rare events a buyer defines; the page does not offer it for world models or mention matched steering or pedal data.
- [WorldFailBench](https://arxiv.org/abs/2610.33565) (paper, near): Tests seven world models on whether they reproduce how, when and under what conditions robots fail, and finds substantial gaps in all three.
- [FailureGen](https://arxiv.org/abs/2611.22367) (paper, near): Fine-tunes a world model on real successes and failures, then uses it to make new labelled failure videos; a failure detector trained with them improved from 0.41 to 0.51 average precision.
- [AgiBotWorld 2026](https://blog.pebblous.ai/blog/agibot-world-failure-annotation/en/) (open source, near): According to this vendor blog, an open robot dataset keeps failed runs and labels why each failed and whether it could be recovered; a comparison site lists the earlier AgiBot World Beta as non-commercial.
- [VZCrash](https://arxiv.org/abs/2606.06074) (open source, loose): Publishes motion-sensor and speed records from more than 31,000 real commercial-vehicle crashes; the abstract describes no video, so it is not world-model training data by itself.
- [Aktoria Robotics](https://samples.aktoria.com/teleoperation/) (company, near): Sells remote-controlled robot recordings with camera video, robot state and operator commands; its two-armed robot samples carry failure and recovery labels. Press coverage says it records each moment an operator takes over from a stuck robot, and that it raised $6M led by Accel. The pages I opened do not mention world models.
- [Roborax](https://www.roborax.ai/blog/robot-failure-and-recovery-data-collection/) (company, near): Offers to stage robot failures on purpose, have operators recover, and deliver labelled episodes; it also turns a customer's own field interventions into training data. This is a marketing article, and the parts I read are about robot control models.
- [HumanRelay](https://humanrelay.com/) (company, near): Sells first-person recordings of people at work, says failures and recoveries are captured, and markets the data for world models including JEPA. However, its page assigns the failure layer to decision models, not world models, and these are human rather than robot failures.
- [CureWM (World Models Dream of Success)](https://arxiv.org/abs/2610.09134) (paper, same): Shows that released robot world models predict success even for actions that really failed, and repairs them by replaying altered versions of successful runs and recording the result. With equal numbers of failures, these matched replays separated success from failure far better than ordinary collected failures (gap 0.124 against 0.014), though the authors say this does not prove ordinary failures are useless.
- [WorldReforge (Beyond the Happy Path)](https://arxiv.org/abs/2611.33925) (paper, same): Builds 62,000 simulated runs of misaligned or mistimed grasps, trains a world model on them, cuts object-motion error by 28.2%, and reports improvement on real failure videos despite training only in simulation.
- [RoboFailAtlas](https://arxiv.org/abs/2611.41560) (paper, near): Presents 124,354 robot runs covering many kinds of failure across 85 tasks, 29,500 of them with detailed event labels, used to train reward models rather than world models.

## Turned out not to match
- No 'same' match was false: CureWM and WorldReforge are papers on exactly this problem. However, CureWM is weak support for selling recordings, because its best data came from replaying a team's own successful runs, and its hardware test covered two objects on one robot.
- HumanRelay is a loose match, not a near one: it records people, and its page ties outcomes and failures to decision models, not world models.
- Aktoria's revenue claim does not show demand for failure recordings by world-model teams: it covers all its robot data and remote-operation work, and none of the coverage I opened mentions world-model customers.

## World model companies whose pages mention it
- [Inverse Matrix Technology (Physis)](https://physis.inc/blog/article-c0c5ae6c) (does it in house): Its internal data plan names failure sequences as something to include; in a separate interview the founder says rare events such as breaking glass are partly built in simulation, and nothing is sold to others.
- [Physis (Inverse Matrix)](https://eu.36kr.com/en/p/3826129009234824) (does it in house, partly): Partial match: it makes its own rare break-and-spill data, such as shattering glass, by setting up extreme states in simulation for its own training; these are not real recordings and are not sold.
- [PsiBot (灵初智能)](https://www.psibot.ai/en/from-human-skill-to-robotic-mastery-en/) (does it in house): It adds roughly 30% failed attempts, collected on purpose or left over from normal runs, to the world model's training data.
- [AgiBot (智元机器人)](https://www.agibot.com/news/newsroom/agibot-releases-open-source-dataset-agib-72) (sells it): It gives away an open real-robot dataset that deliberately includes missed grasps, collisions, drops and splashes, and names world models as a use.

## LLM companies it came from
Delightful AI, Snorkel AI, Luel, Enjamb Labs, AfterQuery, Deccan AI, Straiker, Collov Labs
