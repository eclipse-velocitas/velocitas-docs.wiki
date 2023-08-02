# Python

## SDK

## Template

# C++

Test coverage for C++ sdk and examples plus C++ template app is already measured in CI workflows.

## SDK

### Integration Tests

Missing:
* Check that each example app is working in all supported runtime configurations


### Unit Tests

Package                      | Line Rate  | Branch Rate | Health 
:----------------------------|-----------:|------------:|:------:
examples.seat-adjuster.src   |       0%   |        0%   |  ❌
examples.set-data-points.src |       0%   |        0%   |  ❌
sdk.include.sdk              |      85%   |        2%   |  ✔
sdk.include.sdk.grpc         |       3%   |        3%   |  ❌
sdk.include.sdk.middleware   |      77%   |       52%   |  ✔
sdk.include.sdk.vdb          |      25%   |       50%   |  ❌
sdk.src.sdk                  |      54%   |       40%   |  ➖
sdk.src.sdk.grpc             |      20%   |        8%   |  ❌
sdk.src.sdk.middleware       |      73%   |       35%   |  ➖
sdk.src.sdk.pubsub           |      18%   |        2%   |  ❌
sdk.src.sdk.vdb              |     100%   |       67%   |  ✔
**Summary**                  |    **45%** |     **24%** |  ❌

## Template

### Integration Tests

Missing:
* Check that the template app can be started and is working in all supported runtime configurations
* Check that each importable example app can be imported, can be started and is working in all supported runtime configurations

### Unit Tests

Package                      | Line Rate  | Branch Rate | Health 
:----------------------------|-----------:|------------:|:------:
app.src                      |       0%   |        0%   |  ❌
**Summary**                  |     **0%** |      **0%** |  ❌

# Devenv-Packages

## devenv-runtimes

### Integration Tests

Tested that runtime is started successfully and all containers (services + app) are running. 

Missing:
- test for correct podspec and helm-chart generation

### Unit Tests

File | Coverage | Lines | Branches |  
-- | -- | -- | -- | --
All files | 37% | 41% | 33% | ❌
runtime-k3d/src/install_deps.py | 0% | 0% | 0% | ❌
runtime-k3d/src/app_deployment/build_vehicleapp.py | 0% | 0% | 0% | ❌
runtime-k3d/src/app_deployment/deploy_vehicleapp.py | 0% | 0% | 0% | ❌
runtime-k3d/src/runtime/controlplane.py | 0% | 0% | 0% | ❌
runtime-k3d/src/runtime/runtime-down.py | 0% | 0% | 0% | ❌
runtime-k3d/src/runtime/runtime-up.py | 0% | 0% | 0% | ❌
runtime-k3d/src/runtime/runtime.py | 0% | 0% | 0% | ❌
runtime-k3d/src/runtime/deployment/gen_helm.py | 29% | 39% | 19% | ❌
runtime-k3d/src/runtime/deployment/gen_podspec.py | 44% | 54% | 35% | ❌
runtime-k3d/src/runtime/deployment/lib.py | 93% | 87% | 100% | ✅
runtime-kanto/src/install_deps.py | 0% | 0% | 0% | ❌
runtime-kanto/src/app_deployment/build_vehicleapp.py | 0% | 0% | 0% | ❌
runtime-kanto/src/app_deployment/deploy_vehicleapp.py | 0% | 0% | 0% | ❌
runtime-kanto/src/runtime/controlplane_kanto.py | 0% | 0% | 0% | ❌
runtime-kanto/src/runtime/runtime_down.py | 0% | 0% | 0% | ❌
runtime-kanto/src/runtime/runtime_kanto.py | 0% | 0% | 0% | ❌
runtime-kanto/src/runtime/runtime_up.py | 0% | 0% | 0% | ❌
runtime-local/src/install_deps.py | 0% | 0% | 0% | ❌
runtime-local/src/local_lib.py | 22% | 22% | 0% | ❌
runtime-local/src/run-dapr-sidecar.py | 0% | 0% | 0% | ❌
runtime-local/src/run-vehicle-app.py | 0% | 0% | 0% | ❌
runtime-local/src/run_service.py | 30% | 42% | 18% | ❌
runtime-local/src/runtime-up.py | 0% | 0% | 0% | ❌
velocitas_lib/src/velocitas_lib/__init__.py | 84% | 84% | 83% | ✅
velocitas_lib/src/velocitas_lib/middleware.py | 91% | 83% | 100% | ✅
velocitas_lib/src/velocitas_lib/services.py | 87% | 93% | 81% | ✅
velocitas_lib/src/velocitas_lib/variables.py | 95% | 97% | 93% | ✅



