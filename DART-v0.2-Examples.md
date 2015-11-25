# This Page Is Under Construction. See [v0.1](DART-v0.1-Examples) instead.

**Note:** To run all the commands in these examples, you have to first [Build the DART Software](Building-DART-v0.2-Software). Since DMPLC, MADARA and GAMS keep evolving rapidly, these examples have only been tested with specific branches of these tools. It is therefore important to install DART using our [instructions](Building-DART-v0.2-Software) since they ensure that appropriate branches have been compiled. Also, to perform the verification steps, you have to download and install `CBMC` either from their [website](http://www.cprover.org/cbmc), or on Ubuntu:

```
sudo apt-get install cbmc
```

To watch the videos you will need a player. We recommend [VLC](http://www.videolan.org/vlc/index.html).

# Example 1. Basic Collision Avoidance: 3 UAVs

This example demonstrates a synchronous collision avoidance protocol between distributed agents moving on a 2-dimensional grid. Agents can only move from one cell to an adjacent cell. Collision avoidance is ensured by "locking" a cell before moving into it.

## Verification of Correct Version

To verify this example with 2 nodes and 5 rounds using CBMC run the following commands:

```
cd $DMPL_ROOT/docs/tutorial
dmplc --roles uav:Uav:2 -r 5 -s -rp NoCollision -o example-01.c example-01.dmpl
cbmc example-01.c
```

This should finish with the following line:

```
VERIFICATION SUCCESSFUL
```

The above uses a 10x10 grid hardcoded in the example. To verify with a different grid size, e.g., 6x6, run the following commands:

```
cd $DMPL_ROOT/docs/tutorial
dmplc --DX 6 --DY 6 --roles uav:Uav:2 -r 5 -s -rp NoCollision -o example-01.c example-01.dmpl
cbmc example-01.c
```

You can change the number of nodes and rounds via the options `--roles` and `-r` to `dmplc` respectively. Specifically, to verify with `N` nodes, use the option `--roles uav:Uav:N`. Run `dmplc -h` for a full list of options.

## Verification of Buggy Version

To demonstrate the power of model checking, we have also created two versions of this example that have subtle bugs in the way a cell is locked. You can verify them and find that a counterexample to the collision avoidance property exists as follows:

### Buggy Version 1

```
cd $DMPL_ROOT/docs/tutorial
dmplc --roles uav:Uav:2 -r 5 -s -rp NoCollision -o example-01.bug1.c example-01.bug1.dmpl
cbmc example-01.bug1.c
```

### Buggy Version 2

```
cd $DMPL_ROOT/docs/tutorial
dmplc --roles uav:Uav:2 -r 5 -s -rp NoCollision -o example-01.bug2.c example-01.bug2.dmpl
cbmc example-01.bug2.c
```

## Simulation

To run the basic collision avoidance example with 3 DART nodes, enter the following commands.

```
cd $DMPL_ROOT/docs/tutorial
dmpl-sim.sh example-01.mission
```

A V-REP window will open and simulation will start automatically. Here is a [video](http://cps-sei.github.io/dart/videos.html#ex01-1) of what you can expect to see. Output from all processes spawned (V-REP and the 3 DART nodes) will be saved in `outdir`. Replace `outdir` with any suitable directory name by editing `example-01.mission` and rerunning the simulation. You can also change other simulation parameters by editing `example-01.mission` appropriately. This holds for all examples here. To run with a slightly different initial configuration, enter the following commands:

```
cd $DMPL_ROOT/docs/tutorial
dmpl-sim.sh example-01-2.mission
```

Here is a [video](http://cps-sei.github.io/dart/videos.html#ex01-2) of what you can expect to see.

# Example 2. UAV Leader Protection: 5 UAVs

## Verification

To verify this example with 5 rounds using CBMC run the following commands:

```
cd $DMPL_ROOT/docs/tutorial
# sequentialize
-- FOR 10x10 grid : expect 15 min. to model check --
dmplc --roles uav:Leader:1:uav:Protector:4 -r 5 -s -rp NoCollision -o example-02.c example-02.dmpl example-02-AADL.dmpl
-- FOR 6x6 grid : expect 13 sec. to model check --
dmplc --DX 6 --DY 6 --roles uav:Leader:1:uav:Protector:4 -r 5 -s -rp NoCollision -o example-02.c example-02.dmpl example-02-AADL.dmpl
#
# now model check
cbmc example-02.c
```

This should finish in about 15m (intel core i7, 3+ GHz) for 10x10 grid, and 13s for 6x6 grid, and end with the following line:

```
VERIFICATION SUCCESSFUL
```

To illustrate a verification failure, run the following commands:

```
cd $DMPL_ROOT/docs/tutorial
dmplc --DX 6 --DY 6 --roles uav:Leader:1:uav:Protector:4 -r 5 -s -rp NoCollision -o example-02.bug1.c example-02.bug1.dmpl example-02-AADL.dmpl
cbmc example-02.bug1.c
```

and you will see CBMC terminate with:

```
VERIFICATION FAILED
```

## Simulation

To run the five UAV tight-formation leader-protection example on a large map, enter the following commands. Simulation will start automatically in a new V-REP window.

```
cd $DMPL_ROOT/docs/tutorial
dmpl-sim.sh example-02.mission
```

To run the example on a small map, enter the following commands. Here is a [video](http://cps-sei.github.io/dart/videos.html#ex02-1) of what you can expect to see.

```
cd $DMPL_ROOT/docs/tutorial
dmpl-sim.sh example-02-2.mission
```

# Example 3. UAV Leader Protection: 9 UAVs Loose Formation

## Verification

To verify this example with 5 rounds using CBMC run the following commands:

```
cd $DMPL_ROOT/docs/tutorial
dmplc --roles uav:Leader:1:uav:Protector:8 -r 5 -s -rp NoCollision -o example-03.c example-03.dmpl
cbmc example-03.c
```

This should finish with the following line:

```
VERIFICATION SUCCESSFUL
```

The above uses a 10x10 grid hardcoded in the example. To verify with a different grid size, e.g., `6x6`, run the following commands.

```
cd $DMPL_ROOT/docs/tutorial
dmplc --DX 6 --DY 6 --roles uav:Leader:1:uav:Protector:8 -r 5 -s -rp NoCollision -o example-03.c example-03.dmpl
cbmc example-03.c
```

## Simulation

To run the five UAV tight-formation leader-protection example on a large map, enter the following commands.

```
cd $DMPL_ROOT/docs/tutorial
dmpl-sim.sh example-03.mission
```

To run the example on a small map, enter the following commands. Here is a [video](http://cps-sei.github.io/dart/videos.html#ex03-1) of what you can expect to see.

```
cd $DMPL_ROOT/docs/tutorial
dmpl-sim.sh example-03-2.mission
```

NOTE: remember to disable any firewalls or enable multicast for the firewall or the V-REP simulation will not progress due to lost messages. 

# Example 4. UAV Leader Protection: 9 UAVs Tight Formation

## Verification

This example cannot be verified with our current approach since its correctness depends on assumptions about the relative velocities of the different nodes. This is something we cannot model at the moment, but is part of our ongoing research. To verify this example with 10 rounds using CBMC run the following commands:

```
cd $DMPL_ROOT/docs/tutorial
dmplc --roles uav:Leader:1:uav:Protector:8 -r 10 -s -rp NoCollision -o example-04.c example-04.dmpl
cbmc example-04.c
```

This should finish with the following line:

```
VERIFICATION FAILED
```

The above uses a 10x10 grid hardcoded in the example. To verify with a different grid size, e.g., 6x6, run the following commands:

```
cd $DMPL_ROOT/docs/tutorial
dmplc --DX 6 --DY 6 --roles uav:Leader:1:uav:Protector:8 -r 10 -s -rp NoCollision -o example-04.c example-04.dmpl
cbmc example-04.c
```

which should also finish with the following line (but more quickly):

```
VERIFICATION FAILED
```

## Simulation

To run the nine UAV tight-formation leader-protection example on a large map, enter the following commands.

```
cd $DMPL_ROOT/docs/tutorial
dmpl-sim.sh example-04.mission
```

To run the example on a small map, enter the following commands. Here is a [video](http://cps-sei.github.io/dart/videos.html#ex04-1) of what you can expect to see.

```
cd $DMPL_ROOT/docs/tutorial
dmpl-sim.sh example-04-2.mission
```

# Example 5. UAV Leader Protection: 5 UAVs with Self-Adaptive Formation Change

## ZSRM Schedulability Analysis with OSATE

1. **Import Project:** Run osate, with the ZSRM scheduling plugin installed. Right click the background of the AADL Navigator pane (on the left), and select Import..., then General -> Existing Projects into Workspace. Pick Select root directory, and click Browse.... Select the dmpl/docs/tutorial/example-05 folder within the DART git repository. Click Finish.
2. **Run Analysis:** Open example05.aadl, under example-05 and packages, in the AADL Navigator pane. In the Outline pane (on the right), right click System Impl swarm_protection.i (at the bottom) and select Instantiate System. Select example05_swarm_protection_i_Instance.aaxl2 under instances in the AADL Navigator, but you don't need to open it. Select Analyses > Scheduling > ZSRM Schedule a bound system from the main menu, while the AADL Navigator pane has focus (not the editor).
3. **To illustrate a failure**, that is the system is NOT schedulable: Edit  example05.aadl, and change Compute_Execution_Time for the adaptation_manager_thread from 10000 us .. 20000 us to 10000000 us .. 20000000 us (this declares the execution time to be equal to the period of 1000 ms for the adaptation_manager_thread), click Save, right click on example05_swarm_protection_i_Instance.aaxl2, in the AADL Navigator and select Reinstantiate selected instance and rerun the ZSRM Schedule a bound system from the main menu as before–the result should report as unschedulable. Simply revert your changes to get back to a schedulable solution.

## Verification

To verify this example with 5 rounds using CBMC run the following commands:

```
cd $DMPL_ROOT/docs/tutorial/example-05/dmpl
dmplc --DX 6 --DY 6 -n 5 -r 5 -s -o example-05.c example-05.dmpl
cbmc example-05.c
```

This should finish with the following line:

```
VERIFICATION SUCCESSFUL
```

To see a verification failure, run the following commands:

```
cd $DMPL_ROOT/docs/tutorial/example-05/dmpl
dmplc --DX 6 --DY 6 -n 5 -r 5 -s -o example-05.bug1.c example-05.bug1.dmpl
cbmc example-05.bug1.c
```

This should finish with the following line:

```
VERIFICATION FAILED
```

## Simulation

To run the example on a small map, enter the following command. The top right quadrant of the map is red, indicating an area with high hazard. Once all 5 UAVs are visible in the V-Rep window, click the play button in the window.

```
cd $DMPL_ROOT/docs/tutorial/example-05/dmpl
make example-05
dmpl-sim.sh example-05.mission
```

Here is a [video](http://cps-sei.github.io/dart/videos.html#ex05-1) of what you might expect to see. Note that the nodes switch to the tight formation before they enter the high hazard area, and back to the loose formation after they leave the high hazard area.

# Troubleshooting Tips

**Troubleshooting tip #1:** if the UAVs are present in the V-Rep simulator but do not move/progress once the play button is pressed, check your firewall settings. V-Rep uses multicast packets and these may be blocked by the firewall (fairly common). 

**Troubleshooting tip #2:** if the UAVs are present in the V-Rep simulator but do not move/progress once the play button is pressed, check your network settings. If there is no network connectivity (that is no WiFi networking or no cabled networking) and there is no default route, packets will not be properly distributed, therefore the temporary workaround would be to add a default route to the local/loopback network device (e.g., `sudo route add default lo`). (not very common)

**Troubleshooting tip #3:** if V-Rep launches with a dialog present (e.g., OpenGL settings), this prevents the script from automating V-Rep and the simulation will not work properly as per the instructions. To disable this type of dialog messaging, edit `$VREP_ROOT/system/usrset.txt` and change the `Messaging` setting to `true` thereby disabling these dialogs (i.e., there are three settings doNotShowOpenglSettingsMessage, doNotShowCrashRecoveryMessage, and doNotShowUpdateCheckMessage) (fairly common).

**Troubleshooting tip #4:** Each example may require a different branch (see the description for each example). Upon switch to another branch, the `MADARA_ROOT`, `GAMS_ROOT`, and `DMPL_ROOT` environment variables will need to be rebuilt. This will be repaired soon (declared on 25 MAR 2015–if I have anything to say about it). It is possible that all the example should work properly based on the following

```
cd $MADARA_ROOT
make clean >/dev/null 2>&1; git checkout dart-example-04
make tests=1
cd $GAMS_ROOT;
make clean >/dev/null 2>&1; git checkout dart-example-04
make clean; make tests=1 vrep=1
cd $DMPL_ROOT
make clean >/dev/null 2>&1; git checkout example-04
make clean; make MZSRM=0
```