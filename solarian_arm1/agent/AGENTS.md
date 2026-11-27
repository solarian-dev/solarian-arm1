### solarian-arm1

<!-- Added to the AGENTS.md of every project that installs this plugin. -->

- Provides: `Arm1Module` (`from solarian_arm1.arm import Arm1Module`, entry point `arm-1`), a six-joint arm on Feetech servos (an SO-100 with an extra wrist joint), with Mink IK for Cartesian `x, y, z, rx, ry, rz` targets. `from solarian_arm1 import ARM_MJCF_PATH` is its sim model, which exports a `flange` site.
- Config: `solarian install` seeds none. Copy `conf_arm.yaml` from the installed package to `conf/modules/<attribute>.yaml` (for example `right_arm.yaml`), set the servo ids, and replace `actuator_port: /dev/ttyACM0` with `${deployment.actuator_port_<attribute>}`, adding that key to every deployment profile.
- Pass the gripper's tool point to IK, or Cartesian targets move the flange instead of the fingertips: `Arm1Module(ik_tcp=Gripper1FeetechModule.tcp_from_flange)`. In the scene, attach the gripper by site: `ModuleAttachment(module="right_gripper", mjcf=GRIPPER_MJCF, parent_site="right/flange", child_site="flange", prefix="right_gripper/")`, with the arm attached under `prefix="right/"`.
- Install `solarian-arm1[hardware]` only on the machine wired to the arm; without the servo SDK the module still imports, so the relay and controller can build the schema.
