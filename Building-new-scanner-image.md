To build a new scanner image:
- Get access to a Centos 8 or RHEL 8 machine
- Install podman
- clone this repository
- `cd /pipelines/scanning/images/scanner`
- `./build-local.sh`
- The output image is: `icp4apps/scanner:latest`
- Create a new release, for example, 