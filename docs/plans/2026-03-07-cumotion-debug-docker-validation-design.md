# cuMotion Debug Docker Validation Design

**Date:** 2026-03-07

## Goal

Build a split Docker environment for `isaac_ros_cumotion` issue investigation on `release-4.2`
with `Ubuntu 24.04`, `ROS 2 Jazzy`, and `Isaac Sim 5.1`, then add explicit validation paths
and runtime fingerprinting so the team can distinguish shared-state bugs from ABI, overlay,
transport, or serialization problems.

## Scope

This design covers:

- A two-container runtime:
  - `ros-dev` for Isaac ROS build, launch, and debugging
  - `sim` for Isaac Sim 5.1 execution
- Validation paths that separately exercise:
  - `Path A`: Python action client -> `/cumotion/move_group`
  - `Path B`: minimal C++ action client -> `/cumotion/move_group`
  - `Path C`: MoveIt plugin path via `/move_action`
- Runtime provenance collection for:
  - shared libraries
  - Python modules
  - overlay vs apt package resolution
  - `moveit_msgs/action/MoveGroup` build/runtime identity
- Acceptance reporting for startup order, warmup sensitivity, stale reuse, empty success payloads,
  intermittent `No trajectory`, and failure-code collapse
- Release-targeting notes for `release-4.2` vs `main`

This design does not include the bug fix itself. The first deliverable is an environment and
validation harness that can prove where the fault exists.

## Constraints

- Repository target: `isaac_ros_cumotion` `release-4.2`
- Host target: `Ubuntu 24.04`, `ROS 2 Jazzy`
- Simulator target: `Isaac Sim 5.1`
- Official Isaac ROS docs assume Docker-mode development for the ROS side.
- Official Isaac Sim 5.1 docs emphasize environment separation because Isaac Sim uses
  Python 3.11 while the system ROS environment may differ.
- The current repository does not already contain a root-level Docker environment for this setup.
- Existing `curobo_core/curobo/docker/*` assets target older Isaac Sim and Ubuntu combinations and
  are not suitable as-is for this scenario.

## Architecture

### Container Split

#### `ros-dev`

Purpose:

- Build the workspace
- Run `isaac_ros_cumotion`, examples, MoveIt, RViz, and debug tooling
- Execute all three validation paths
- Collect runtime fingerprints and acceptance-matrix output

Base strategy:

- Extend the official Isaac ROS 4.2 development image rather than building a full stack from
  scratch
- Mount this repository into the container workspace
- Use host networking to reduce ROS 2 DDS discovery variables
- Install only debugging and validation dependencies on top of the base image

#### `sim`

Purpose:

- Run official `Isaac Sim 5.1`
- Publish simulated robot state, sensors, and ROS bridge traffic
- Support both GUI and headless reproduction modes

Base strategy:

- Use `nvcr.io/nvidia/isaac-sim:5.1.0` directly
- Keep persistent volumes for cache, logs, config, and package data
- Use host networking for direct ROS 2 communication with `ros-dev`

### Runtime Topology

- `network_mode: host` for both containers
- Shared host GPU access through NVIDIA container runtime
- Separate logs for `ros-dev` and `sim`
- No direct bind mount of the workspace into `sim`
- Explicit wrapper scripts for:
  - entering `ros-dev`
  - launching `sim` in GUI mode
  - launching `sim` in headless mode
  - DDS and topic checks

## Validation Design

### Path A: Python Direct Client

Purpose:

- Test `rclpy` client behavior against the `rclpy` `/cumotion/move_group` server without
  MoveIt plugin involvement

Required observations:

- action result code
- `MoveItErrorCodes`
- `planned_trajectory` point count
- `trajectory_start` presence
- `planning_time`
- whether the returned payload is empty/default despite `SUCCEEDED`

### Path B: Minimal C++ Direct Client

Purpose:

- Test `rclcpp_action` behavior against the same `/cumotion/move_group` server
- Separate Python-server issues from cross-language client interaction or action transport issues

Required observations:

- same result fields as Path A
- explicit logs for goal acceptance, result callback ordering, and final payload contents

### Path C: MoveIt Plugin Path

Purpose:

- Reproduce the exact plugin-backed workflow through `/move_action`
- Validate interaction among MoveIt, the cuMotion plugin, and the `/cumotion/move_group` server

Required observations:

- same result fields as Paths A/B
- plugin-side state transitions
- whether stale or empty results appear only in plugin-mediated execution

### Shared Scenario Matrix

Every path must run the same request sequence:

1. First request before planner warmup
2. First request after planner warmup
3. Repeated valid requests after warmup
4. Invalid request followed by valid request
5. Valid request followed by a different valid request

For every run, report whether the path can reproduce:

- success with empty trajectory
- stale trajectory reuse
- intermittent `No trajectory`
- failure-code collapse

Do not treat the issue as fixed unless every relevant path has been validated independently.

## Runtime Provenance and ABI Checks

The environment must collect evidence for both build-time and runtime identity.

### Shared Libraries

Capture:

- `LD_LIBRARY_PATH`
- `AMENT_PREFIX_PATH`
- `COLCON_PREFIX_PATH`
- `ros2 pkg prefix` for `isaac_ros_cumotion`, `isaac_ros_cumotion_moveit`, and `moveit_msgs`
- `ldd` output for the cuMotion plugin library and related binaries
- loaded library evidence from either:
  - `/proc/<pid>/maps`, or
  - `LD_DEBUG=libs` on targeted processes

### Python Modules

Capture:

- `PYTHONPATH`
- `sys.path`
- `module.__file__` for:
  - `isaac_ros_cumotion`
  - `isaac_ros_moveit_goal_setter`
  - `moveit_msgs`
  - any generated action bindings used by the test clients

### Overlay and Apt Mixing

The validation must explicitly answer:

- whether apt-installed and source-overlay packages are mixed
- whether the active package prefixes come from `/opt/ros`, workspace `install/`, or both
- whether source/apt version skew can explain empty/default action result payloads

### Action Definition Identity

The validation must compare build-time and runtime identity for `moveit_msgs/action/MoveGroup`.

Evidence should include:

- origin path of the action definition or generated artifacts
- generated Python/C++ artifact locations
- a stable hash of the relevant action definition inputs or generated outputs

The report must conclude whether the action definition is identical at build and runtime.

## Fault Classification Rules

The final report must classify observed failures into one of these buckets, based on evidence:

- `server-side result finalization`
- `client-side shared-state race`
- `rclpy <-> rclcpp_action interaction`
- `action payload transport / type / serialization mismatch`

If the server logs a non-empty result while the client sees:

- `SUCCEEDED`
- empty/default payload
- zero trajectory points

the validation harness must explicitly determine which bucket best explains the discrepancy.

## Startup Order and Warmup Sensitivity

The harness must distinguish:

- first request before warmup
- first request after warmup
- repeated post-warmup requests
- invalid -> valid recovery
- valid -> different valid request behavior

This is required to answer whether an early bad result can poison later requests.

## Artifacts and Reporting

The implementation should emit:

- per-path logs
- per-request structured summaries
- runtime provenance snapshots
- an acceptance matrix in compact tabular form:

`path | first request | repeated requests | invalid->valid recovery | success+empty seen | stale reuse seen | final status`

## Release Targeting

The final report must explicitly comment on:

- whether the eventual fixes are suitable for `release-4.2` backport
- whether any candidate fix is safe only on `main`
- whether `main` and `release-4.2` differ in callback ordering, result handling, or other behavior
  that affects interpretation of the bug

## Recommended Deliverables

1. `docker/` layout with split `ros-dev` and `sim` services
2. validation scripts for Paths A/B/C
3. runtime fingerprint scripts
4. acceptance-matrix runner
5. operator documentation for launch, reproduction, and evidence collection

## References

- Isaac ROS Getting Started: https://nvidia-isaac-ros.github.io/getting_started/index.html
- Isaac ROS Development Environment: https://nvidia-isaac-ros.github.io/concepts/dev_env/index.html
- cuMotion MoveIt Quickstart: https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_cumotion/isaac_ros_cumotion_moveit/index.html
- cuMotion with Isaac Sim tutorial: https://nvidia-isaac-ros.github.io/concepts/manipulation/cumotion_moveit/tutorial_isaac_sim.html
- Isaac Sim 5.1 Container Installation: https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/install_container.html
