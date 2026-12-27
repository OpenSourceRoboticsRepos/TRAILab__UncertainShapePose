# UncertainShapePose

Code of "Uncertainty-aware 3D Object-Level Mapping with Deep Shape Priors" (ICRA 2024). From RGB-D views of one
object it estimates a 9-DoF pose and a DeepSDF shape code, both with uncertainty, by 200 Adam iterations.

## Run
`python run_system.py --config configs/config_scannet.json --sequence_dir ./data/dataset/scannet_mini --save_root ./output/test --scene_name scene0568_00`
Options are in `utils/args.py` (`--view_num`, `--random_seed`, `--num_iterations`, `--pose_init_method`). A CUDA GPU is required.

## Structure
- `run_system.py`: scenes -> chairs -> frame selection -> initial pose -> optimization -> pictures -> evaluation.
- `data_association/init_pose_estimator.py`: initial pose, ICP of a mean chair at 18 yaw angles on one frame.
- `reconstruct/optimizer.py`, `reconstruct/loss.py`: 3D SDF loss and 2D rendering loss with energy score.
- `uncertainty/`: energy score, probabilistic rendering, mesh with uncertainty colours. `deep_sdf/`: decoder.
- `utils/scannet*.py`, `utils/scan2cad.py`: data and annotation; `utils/evo.py`: metrics.

## Notes
- Object masks and the object-to-frame association come from the ScanNet/Scan2CAD annotation by default.
- `utils/evo.py` never imports `box3d_overlap` (pytorch3d), so its IoU is always nan.
- `utils/evo.py` adds the DeepSDF offset without rotation and scale, which moves the evaluated mesh.

## Docker
See the header of `Dockerfile`. `docker/fetch_data.sh` gets the data, `docker/run_demo.sh` runs the README demo,
`docker/evaluate.py` measures the saved results against the annotation with its own code.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/trailab__uncertainshapepose:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/trailab__uncertainshapepose:demo osrr/trailab__uncertainshapepose:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
- `docker/suggested_fixes.patch`: corrections of the DeepSDF offset and the IoU import in `utils/evo.py`, not applied in the image.
