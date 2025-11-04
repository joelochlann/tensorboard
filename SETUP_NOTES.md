# TensorBoard Development Setup on macOS

This document describes the setup process for building and running TensorBoard from source on macOS.

## Prerequisites

- macOS with Xcode Command Line Tools installed
- Homebrew package manager
- Bazel 6.5.0 or higher (specified in WORKSPACE)

## Issues Encountered and Fixes

### 1. zlib Compilation Error on macOS

**Problem**: The zlib dependency (from gRPC) had macro conflicts with newer macOS SDK headers. The zlib code incorrectly defines `fdopen` as `NULL` on modern macOS, causing compilation errors.

**Solution**: Added compiler flags to `.bazelrc` to undefine the problematic macros for zlib files:

```bash
# Workaround for zlib build issues on macOS with newer SDKs
# Undefine macros that cause zlib to incorrectly define fdopen as NULL
build --per_file_copt=external/zlib@-UTARGET_OS_MAC,-UMACOS
build --host_per_file_copt=external/zlib@-UTARGET_OS_MAC,-UMACOS
```

### 2. Python Version Compatibility

**Problem**: Python 3.14 is too new - TensorFlow nightly doesn't have wheels for Python 3.14 yet.

**Solution**: Used Python 3.13 instead, which has compatible TensorFlow nightly builds.

## Setup Steps

### 1. Install uv (Fast Python Package Manager)

```bash
brew install uv
```

### 2. Create Virtual Environment

```bash
uv venv tf --python 3.13
```

This creates a virtual environment in the `tf` directory using Python 3.13.

### 3. Install Dependencies

```bash
source tf/bin/activate
uv pip install tf-nightly -r tensorboard/pip_package/requirements.txt -r tensorboard/pip_package/requirements_dev.txt
```

This installs:
- TensorFlow nightly build
- TensorBoard runtime dependencies
- TensorBoard development dependencies

### 4. Uninstall tb-nightly

```bash
uv pip uninstall tb-nightly
```

This removes the pre-built TensorBoard package so you can run your development version.

## How to Run

### Build and Run TensorBoard

From the repository root with the virtual environment activated:

```bash
source tf/bin/activate
bazel run //tensorboard:tensorboard -- --logdir logs
```

This will:
1. Build TensorBoard from source using Bazel
2. Launch TensorBoard on http://localhost:6006/
3. Read log files from the `logs` directory

### Alternative: Build Only

To just build without running:

```bash
bazel build //tensorboard:tensorboard
```

The binary will be located at: `bazel-bin/tensorboard/tensorboard`

### Development with Fast Rebuilds

For faster development iteration, use `ibazel` (incremental Bazel) with the dev target:

```bash
yarn run ibazel run tensorboard:dev -- -- --logdir logs
```

This watches for file changes and automatically rebuilds only what's needed.

## Expected Warnings

You may see some warnings during startup - these are normal:
- `UserWarning: pkg_resources is deprecated` - from setuptools
- `SyntaxWarning: invalid escape sequence` - from older markdown library versions
- `TensorFlow installation not found - running with reduced feature set` - expected when running from source

## Additional Resources

- See `DEVELOPMENT.md` for more detailed development information
- See `README.md` for general TensorBoard documentation
