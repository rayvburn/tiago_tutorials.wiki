Contents of an exemplary `pose.yaml` file from `~/.pal/pose.yaml`:

```yaml
{initial_cov_aa: 0.02, initial_cov_xx: 0.01, initial_cov_yy: 0.01, initial_pose_a: 3.0,initial_pose_x: 3, initial_pose_y: 2.0}
```

---

If one is willing to perform person detection, clone [this](https://github.com/pal-robotics/pal_person_detector_opencv) package to the workspace:

    git clone https://github.com/pal-robotics/pal_person_detector_opencv.git