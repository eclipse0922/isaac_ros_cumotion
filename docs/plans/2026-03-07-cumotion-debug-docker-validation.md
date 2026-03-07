# cuMotion Debug Docker Validation Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a split `ros-dev` and `sim` Docker environment plus validation harnesses that can independently reproduce and classify the cuMotion action-result issue across direct Python, direct C++, and MoveIt-plugin paths.

**Architecture:** The implementation keeps Isaac ROS and Isaac Sim in separate host-networked containers to avoid Python and runtime coupling. Validation logic lives on the ROS side, where small direct clients, runtime fingerprint scripts, and an acceptance-matrix runner can compare server behavior, client behavior, and overlay provenance without changing the production planner logic first.

**Tech Stack:** Docker Compose, Bash, ROS 2 Jazzy, Isaac ROS 4.2, Isaac Sim 5.1, Python (`rclpy`), C++ (`rclcpp_action`), MoveIt 2

---

### Task 1: Scaffold the Docker workspace layout

**Files:**
- Create: `docker/compose.yaml`
- Create: `docker/.env.example`
- Create: `docker/README.md`
- Create: `docker/scripts/ros-enter.sh`
- Create: `docker/scripts/run-sim-gui.sh`
- Create: `docker/scripts/run-sim-headless.sh`

**Step 1: Write the failing config scaffold**

Create the files with placeholders for:

- `ros-dev` service
- `sim` service
- GUI and headless profiles
- `ROS_DOMAIN_ID`, `DISPLAY`, `USER_ID`, `GROUP_ID`, `ISAAC_SIM_IMAGE_TAG`

**Step 2: Run config rendering to verify what is still missing**

Run: `docker compose -f docker/compose.yaml --env-file docker/.env.example config`
Expected: Either full rendered config or a clear failure for an intentionally incomplete field.

**Step 3: Fill in the minimal valid Compose structure**

Implement:

- `network_mode: host`
- GPU access
- persistent Isaac Sim cache/config/log/data mounts
- repository bind mount into `ros-dev`
- shell wrappers that call `docker compose` instead of raw `docker run`

**Step 4: Re-run config rendering**

Run: `docker compose -f docker/compose.yaml --env-file docker/.env.example config`
Expected: PASS with both services rendered.

**Step 5: Commit**

```bash
git add docker/compose.yaml docker/.env.example docker/README.md docker/scripts/ros-enter.sh docker/scripts/run-sim-gui.sh docker/scripts/run-sim-headless.sh
git commit -m "feat: scaffold split docker debug environment"
```

### Task 2: Create the ROS development image overlay

**Files:**
- Create: `docker/ros/Dockerfile`
- Create: `docker/ros/entrypoint.sh`
- Create: `docker/ros/setup_overlay.sh`
- Modify: `docker/compose.yaml`

**Step 1: Write the failing image build definition**

Base the image on the official Isaac ROS 4.2 development image and add only:

- shell/debug tools
- package-introspection tools
- build helpers for the C++ validation client

**Step 2: Run a build to expose missing package names or ARGs**

Run: `docker compose -f docker/compose.yaml build ros-dev`
Expected: FAIL if package names, base image tag, or shell paths are wrong.

**Step 3: Implement the minimal valid image**

Ensure:

- non-interactive apt usage
- deterministic environment variables
- workspace mount path is documented and consistent
- entrypoint can source `/opt/ros/jazzy` and local overlays

**Step 4: Re-run the build**

Run: `docker compose -f docker/compose.yaml build ros-dev`
Expected: PASS.

**Step 5: Commit**

```bash
git add docker/ros/Dockerfile docker/ros/entrypoint.sh docker/ros/setup_overlay.sh docker/compose.yaml
git commit -m "feat: add ros debug image overlay"
```

### Task 3: Add simulator service profiles and baseline health checks

**Files:**
- Modify: `docker/compose.yaml`
- Create: `docker/scripts/check-dds.sh`
- Create: `docker/scripts/check-sim-compatibility.sh`

**Step 1: Write the failing health-check scripts**

Add script stubs for:

- Isaac Sim compatibility check
- DDS/topic discovery check between `sim` and `ros-dev`

**Step 2: Run shell syntax validation**

Run: `bash -n docker/scripts/check-dds.sh`
Expected: PASS after script is filled in.

Run: `bash -n docker/scripts/check-sim-compatibility.sh`
Expected: PASS after script is filled in.

**Step 3: Implement profile-aware launcher logic**

Support:

- GUI mode using `DISPLAY` and Xauthority
- headless mode for reproduction and log collection
- Isaac Sim compatibility invocation from the official image

**Step 4: Verify Compose profiles**

Run: `docker compose -f docker/compose.yaml --profile gui config`
Expected: PASS.

Run: `docker compose -f docker/compose.yaml --profile headless config`
Expected: PASS.

**Step 5: Commit**

```bash
git add docker/compose.yaml docker/scripts/check-dds.sh docker/scripts/check-sim-compatibility.sh
git commit -m "feat: add sim profiles and health checks"
```

### Task 4: Add runtime provenance collection

**Files:**
- Create: `docker/validation/collect_runtime_fingerprints.sh`
- Create: `docker/validation/hash_movegroup_action.sh`
- Create: `docker/validation/report_environment.py`
- Modify: `docker/README.md`

**Step 1: Write the failing provenance script**

The script must capture:

- `AMENT_PREFIX_PATH`
- `COLCON_PREFIX_PATH`
- `PYTHONPATH`
- `LD_LIBRARY_PATH`
- `ros2 pkg prefix` results for `isaac_ros_cumotion`, `isaac_ros_cumotion_moveit`, `moveit_msgs`

**Step 2: Verify shell and Python syntax**

Run: `bash -n docker/validation/collect_runtime_fingerprints.sh`
Expected: PASS.

Run: `python3 -m py_compile docker/validation/report_environment.py`
Expected: PASS.

**Step 3: Implement runtime origin reporting**

Add:

- Python `module.__file__` reporting
- `ldd` on plugin libraries and test binaries
- hash generation for `moveit_msgs/action/MoveGroup` related artifacts
- output directory structure under a dedicated `artifacts/` directory

**Step 4: Run the scripts in the container and confirm output files appear**

Run: `docker compose -f docker/compose.yaml run --rm ros-dev bash -lc 'docker/validation/collect_runtime_fingerprints.sh artifacts/runtime'`
Expected: PASS with captured provenance files.

**Step 5: Commit**

```bash
git add docker/validation/collect_runtime_fingerprints.sh docker/validation/hash_movegroup_action.sh docker/validation/report_environment.py docker/README.md
git commit -m "feat: add runtime provenance collection"
```

### Task 5: Implement Path A Python direct client

**Files:**
- Create: `docker/validation/path_a_python_client.py`
- Create: `docker/validation/requests/path_a_requests.yaml`
- Create: `docker/validation/lib/result_summary.py`

**Step 1: Write the failing client skeleton**

Implement a direct `rclpy` action client to `/cumotion/move_group` that prints:

- action status
- `error_code.val`
- trajectory count
- trajectory point count
- `planning_time`

**Step 2: Verify Python syntax**

Run: `python3 -m py_compile docker/validation/path_a_python_client.py docker/validation/lib/result_summary.py`
Expected: PASS.

**Step 3: Implement request-sequence support**

Support named scenarios:

- `before_warmup`
- `after_warmup`
- `repeat_valid`
- `invalid_then_valid`
- `valid_then_different_valid`

**Step 4: Run against a live `/cumotion/move_group` server**

Run: `docker compose -f docker/compose.yaml run --rm ros-dev bash -lc 'python3 docker/validation/path_a_python_client.py --scenario before_warmup'`
Expected: Reaches the server and emits a structured summary, even if planning fails.

**Step 5: Commit**

```bash
git add docker/validation/path_a_python_client.py docker/validation/requests/path_a_requests.yaml docker/validation/lib/result_summary.py
git commit -m "feat: add python direct validation client"
```

### Task 6: Implement Path B minimal C++ direct client

**Files:**
- Create: `docker/validation/path_b_cpp_client/CMakeLists.txt`
- Create: `docker/validation/path_b_cpp_client/package.xml`
- Create: `docker/validation/path_b_cpp_client/src/minimal_move_group_client.cpp`
- Create: `docker/validation/path_b_cpp_client/launch/run_path_b.launch.py`

**Step 1: Write the failing ROS package skeleton**

Create a minimal ROS 2 package with a direct `rclcpp_action` client to `/cumotion/move_group`.

**Step 2: Run a targeted build to expose missing dependencies**

Run: `docker compose -f docker/compose.yaml run --rm ros-dev bash -lc 'colcon build --packages-select path_b_cpp_client --symlink-install'`
Expected: FAIL at first if `package.xml`, `CMakeLists.txt`, or dependencies are incomplete.

**Step 3: Implement the client**

Log:

- goal accepted/rejected
- callback ordering
- `ResultCode`
- `error_code.val`
- trajectory count and point count
- whether a `SUCCEEDED` result carries empty/default payload

**Step 4: Re-run the targeted build**

Run: `docker compose -f docker/compose.yaml run --rm ros-dev bash -lc 'colcon build --packages-select path_b_cpp_client --symlink-install'`
Expected: PASS.

**Step 5: Commit**

```bash
git add docker/validation/path_b_cpp_client/CMakeLists.txt docker/validation/path_b_cpp_client/package.xml docker/validation/path_b_cpp_client/src/minimal_move_group_client.cpp docker/validation/path_b_cpp_client/launch/run_path_b.launch.py
git commit -m "feat: add cpp direct validation client"
```

### Task 7: Implement Path C MoveIt plugin validation

**Files:**
- Create: `docker/validation/path_c_moveit_plugin_runner.sh`
- Create: `docker/validation/requests/path_c_requests.yaml`
- Modify: `docker/README.md`

**Step 1: Write the failing runner shell**

The runner must invoke the MoveIt plugin path through `/move_action` and emit the same summary
fields as Paths A/B.

**Step 2: Validate shell syntax**

Run: `bash -n docker/validation/path_c_moveit_plugin_runner.sh`
Expected: PASS.

**Step 3: Implement request sequencing and log capture**

The runner must record:

- plugin launch logs
- `/move_action` results
- internal `/cumotion/move_group` observations when possible
- stale reuse and empty-success symptoms

**Step 4: Run once against a live MoveIt path**

Run: `docker compose -f docker/compose.yaml run --rm ros-dev bash -lc 'docker/validation/path_c_moveit_plugin_runner.sh --scenario repeat_valid'`
Expected: Produces structured output, even if the scenario reproduces the bug.

**Step 5: Commit**

```bash
git add docker/validation/path_c_moveit_plugin_runner.sh docker/validation/requests/path_c_requests.yaml docker/README.md
git commit -m "feat: add moveit plugin validation path"
```

### Task 8: Build the acceptance-matrix runner

**Files:**
- Create: `docker/validation/run_acceptance_matrix.sh`
- Create: `docker/validation/lib/acceptance_matrix.py`
- Modify: `docker/README.md`

**Step 1: Write the failing matrix runner**

The runner must execute Paths A/B/C independently and emit:

`path | first request | repeated requests | invalid->valid recovery | success+empty seen | stale reuse seen | final status`

**Step 2: Validate syntax**

Run: `bash -n docker/validation/run_acceptance_matrix.sh`
Expected: PASS.

Run: `python3 -m py_compile docker/validation/lib/acceptance_matrix.py`
Expected: PASS.

**Step 3: Implement result aggregation**

Classify each path by:

- success with empty trajectory
- stale trajectory reuse
- intermittent `No trajectory`
- failure-code collapse
- final recommendation

**Step 4: Run the matrix on a prepared environment**

Run: `docker compose -f docker/compose.yaml run --rm ros-dev bash -lc 'docker/validation/run_acceptance_matrix.sh artifacts/matrix'`
Expected: PASS with a compact matrix output and saved raw logs.

**Step 5: Commit**

```bash
git add docker/validation/run_acceptance_matrix.sh docker/validation/lib/acceptance_matrix.py docker/README.md
git commit -m "feat: add acceptance matrix runner"
```

### Task 9: Document release-targeting and operator workflow

**Files:**
- Create: `docs/docker/isaac_ros_cumotion_debug.md`
- Modify: `README.md`

**Step 1: Write the failing documentation outline**

Document:

- prerequisites
- GUI/headless startup
- workspace build flow
- Path A/B/C execution
- provenance collection
- acceptance matrix generation

**Step 2: Verify file references and commands**

Run: `rg -n "TODO|TBD" docs/docker/isaac_ros_cumotion_debug.md README.md`
Expected: No unfinished placeholders.

**Step 3: Add release-targeting guidance**

Include a section that tells operators how to compare:

- `main`
- `release-4.2`

and how to decide whether a future fix is a backport candidate or main-only.

**Step 4: Re-read commands for coherence**

Run: `sed -n '1,260p' docs/docker/isaac_ros_cumotion_debug.md`
Expected: Commands match the files created in earlier tasks.

**Step 5: Commit**

```bash
git add docs/docker/isaac_ros_cumotion_debug.md README.md
git commit -m "docs: add docker debug workflow guide"
```
