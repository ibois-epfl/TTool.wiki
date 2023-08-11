# Run executable
This script builds and then run the standalone TTool program.
```bash
cmake -S . -B build -DOPT_BUILD_TTOOL_EXE=ON && cmake --build build && ./build/ttoolexec -c 0 -l "./assets/calibration_orange_A_1280_720_r.yml" -t -s
```
where,

- `[-h,--help]`: print this message
- `[-c,--camera]`: camera index
- `[-l,--calib]`: calibration file for the camera
- `[-s,--save]`: record video of session, give custom path for output (default: ./default)
- `[-t,--trackPose]`: it saves all poses and objects in a log file