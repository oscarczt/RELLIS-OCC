# RELLIS-OCC: A Benchmark for Off-Road Traversability-Aware Scene Completion

## Introduction

RELLIS-OCC is a benchmark for traversability-aware scene completion (TSC) in off-road environments. Built on [RELLIS-3D](https://github.com/unmannedlab/RELLIS-3D), it provides dense voxel-level annotations that combine scene occupancy with vehicle-dependent traversability costs. The benchmark supports research on structuring partially observed environments for autonomous ground vehicles.

This repository provides dataset documentation and download links. The data packages are hosted on Baidu Netdisk.

## Download

| Package | Download size | Approx. extracted size | Download | Extraction code |
| --- | --- | --- | --- | --- |
| Label-only package | 660 MB | 169 GB (final-label directory) | [Baidu Netdisk](https://pan.baidu.com/s/1IKrJPctC6-af-FomoMm1Jw?pwd=rst2) | `rst2` |
| Full project data package | 36.6 GB | 245 GB | [Baidu Netdisk](https://pan.baidu.com/s/1KV4-KMEIHSJ9RCLsj6t1VQ?pwd=7gsb) | `7gsb` |

## Data Preparation

### Using the label-only package

1. Download `9_gt_generation_template.tar.gz` using the link above.
2. Extract the archive and place the resulting `9_gt_generation_template/` directory under `dataset/`.
3. If image or point cloud inputs are needed, download the corresponding data from the official RELLIS-3D repository and organize them according to the layout below.
4. Preserve the original sequence identifiers, frame identifiers, and filenames when matching sensor observations with the generated labels.

### Using the full project data package

Download and extract `RELLIS-OCC.tar.gz`, then arrange its contents according to the following data layout.

### Data layout

The tree below describes the local data layout after preparation. Data directories are populated from the downloaded packages or the original RELLIS-3D resources.

```text
RELLIS-OCC/
├── dataset/
│   ├── 1_os1_cloud_node_kitti_bin/
│   ├── 2_os1_cloud_node_semantickitti_label_id_20210614/
│   ├── 3_vel_cloud_node_kitti_bin/
│   ├── 4_vel_cloud_node_semantickitti_label_id/
│   ├── 5_pylon_camera_node/
│   ├── 6_pylon_camera_node_label_color/
│   ├── 7_pylon_camera_node_label_id/
│   ├── 8_calibration/
│   ├── 9_gt_generation_template/
│   │   └── preprocess_cost_gt_new/
│   ├── 10_preprocess_output/
│   └── README.md
└── README.md
```

## Data Source and Attribution

RELLIS-OCC builds on [RELLIS-3D](https://github.com/unmannedlab/RELLIS-3D). We thank its authors for sharing the original data. Please cite the [RELLIS-3D paper](https://arxiv.org/abs/2011.12954) and the associated RELLIS-OCC paper, once available, when using this benchmark.

The original RELLIS-3D data retain their [CC BY-NC-SA 3.0 license](https://creativecommons.org/licenses/by-nc-sa/3.0/).
