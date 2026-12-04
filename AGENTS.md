# Repository Guidelines

## Project Structure & Module Organization

This ROS 2 repository bridges camera drivers and higher-level vision processing. `image_pipeline/` is the metapackage; processing lives in `image_proc/`, `depth_image_proc/`, and `stereo_image_proc/`. Supporting packages include `camera_calibration/`, `image_publisher/`, `image_rotate/`, `image_view/`, and `tracetools_image_pipeline/`.

C++ implementations belong in each package's `src/`, with public headers under `include/<package>/`. Calibration Python modules live in `camera_calibration/src/camera_calibration/`. Keep tests in package-local `test/` directories, fixtures in `test/resources/` or `test/data/`, launch files in `launch/`, and documentation and illustrations in `doc/`.

## Build, Test, and Development Commands

Run these commands from the ROS workspace root (`../..` from this checkout), after installing ROS 2 and initializing rosdep. The checked-in CI targets Rolling.

```bash
source /opt/ros/rolling/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
colcon test
colcon test-result --verbose
```

`rosdep` installs declared dependencies; `colcon build` builds workspace packages; the final commands execute tests and report failures. For focused work, use `colcon build --packages-up-to image_proc` and `colcon test --packages-select image_proc`.

Run the processing pipeline with `ros2 launch image_proc image_proc.launch.py namespace:=my_camera`; provide matching camera image and camera-info topics.

## Coding Style & Naming Conventions

CMake packages default to C++20. Follow surrounding ROS style: two-space C++ and CMake indentation, four-space Python indentation, `PascalCase` classes, and descriptive snake_case filenames. Preserve existing method naming and trailing underscores on C++ member variables.

Use the package's ament lint checks through `colcon test`. C++ packages generally use `ament_lint_auto` and `ament_lint_common`; calibration includes flake8 and pep257 checks. Preserve copyright and BSD license notices.

## Testing Guidelines

C++ tests use GoogleTest through ament; Python tests use pytest, unittest, and ROS launch-testing where applicable. Name new tests `test_<behavior>.cpp` or `test_<behavior>.py` and register them in the package's test configuration. Add regression coverage for changed behavior. No numerical coverage threshold is configured. Some calibration tests download fixtures and require network access.

## Commit & Pull Request Guidelines

History uses short descriptive subjects, sometimes prefixed with a package name; merged subjects commonly include a PR number. Follow that style without imposing Conventional Commits.

For review, describe the problem, affected packages, resulting behavior, and validation commands/results. Link related issues and include images when visual output changes. Update relevant documentation for parameter, topic, or launch changes, and keep changes focused.
