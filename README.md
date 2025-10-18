# Abstract in One Sentence

We complement and reorganize the UniKPT dataset, and release a practicable and usable annotation file here ([code: ccUd](https://pan.quark.cn/s/2152899a155e)).

# Bibliography

Our complement is based on the remarkable [UniKPT ](https://github.com/IDEA-Research/X-Pose).&#x20;

If you find this repository useful for your work, please consider citing UniKPT and our works, as follows:

```markup
@inproceedings{chen2025weakshotkeypoint,
title={Weak-shot Keypoint Estimation via Keyness and Correspondence Transfer},
author={Chen, Junjie and Luo, Zeyu and Liu, Zezheng and Jiang, Wenhui and Li, Niu and Fang, Yuming},
booktitle={The Thirty-ninth Annual Conference on Neural Information Processing Systems},
year={2025}
}
```

```markup

@inproceedings{chen2025recurrent,
title={Recurrent Feature Mining and Keypoint Mixup Padding for Category-Agnostic Pose Estimation},
author={Chen, Junjie and Chen, Weilong and Zuo, Yifan and Fang, Yuming},
booktitle={Proceedings of the Computer Vision and Pattern Recognition Conference},
pages={22035--22044},
year={2025}
}
```

```markup

@inproceedings{chen2024meta,
title={Meta-Point Learning and Refining for Category-Agnostic Pose Estimation},
author={Chen, Junjie and Yan, Jiebin and Fang, Yuming and Niu, Li},
booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
pages={23534--23543},
year={2024}
}
```

# UniKPT Dataset Reorganization Instructions

&#x3e; This article repairs and improves the dataset of the paper "X-Pose: Detecting Any Keypoints" to form a practical and usable dataset. Below, this article explains the construction purpose, composition structure, data characteristics, and existing problems of the UniKPT dataset, as well as the reorganized composition structure and data statistics of the UniKPT dataset.

## 📌 Introduction to the original UniKPT dataset

**UniKPT (Unified KeyPoint Dataset)** is a large-scale, cross-category, uniformly annotated keypoint detection dataset, integrating **13 public keypoint datasets**, designed to support **the training and evaluation of general-purpose keypoint detection models**.

The core goal of UniKPT：

* Support universal keypoint detection **across objects, categories, and keypoint definitions**；

* Provide multimodal training data with **text + visual cues**;

* To address the issues of **limited category diversity, inconsistent keypoint definitions, and small scale** in existing datasets.

# Original UniKPT dataset statistics table (organized in the original format)

| Datasets       | Keypoints | Class    | Images | Instances | Unified Images | Unified Instances |
| -------------- | --------- | -------- | ------ | --------- | -------------- | ----------------- |
| COCO           | 17        | 1        | 58,945 | 156,165   | 58,945         | 156,165           |
| 300W-Face      | 68        | 1        | 3,837  | 4,437     | 3,837          | 4,437             |
| OneHand10K     | 21        | 1        | 11,703 | 11,289    | 2,000          | 2,000             |
| Human-Art      | 17        | 1        | 50,000 | 123,131   | 50,000         | 123,131           |
| AP-10K         | 17        | 54       | 10,015 | 13,028    | 10,015         | 13,028            |
| APT-36K        | 17        | 30       | 36,000 | 53,006    | 36,000         | 53,006            |
| MacaquePose    | 17        | 1        | 13,083 | 16,393    | 2,000          | 2,320             |
| Animal Kingdom | 23        | 850      | 33,099 | 33,099    | 33,099         | 33,099            |
| AnimalWeb      | 9         | 332      | 22,451 | 21,921    | 22,451         | 21,921            |
| Vinegar Fly    | 31        | 1        | 1,500  | 1,500     | 1,500          | 1,500             |
| Desert Locust  | 34        | 1        | 700    | 700       | 700            | 700               |
| Keypoint-5     | 55 → 31   | 5        | 8,649  | 8,649     | 2,000          | 2,000             |
| MP-100         | 561 → 293 | 100      | 16,943 | 18,000    | 16,943         | 18,000            |
| **UniKPT**     | **338**   | **1237** | —      | —         | **226,547**    | **418,487**       |

### 🔍 Instructions：

* **Keypoints**：The number of keypoints defined by the original dataset, `→` indicates the actual number used after unification through text description.

* **Class**：Number of object categories (e.g., animal species, object types, etc.)。

* **Images / Instances**：The number of images and instances in the original dataset。

* **Unified Images / Instances**：The actual quantity used after integration (partial datasets were sampled or filtered)。

### 📌Footnote explanation：

1. **Keypoint-5** and **MP-100** have different numbers of keypoints for different categories, originally totaling 55 and 561 respectively, but standardized to 31 and 293 through textual descriptions.

2. **MP-100** includes training subsets from DeepFashion2 and Carfusion.

## ⚠️ Currently, the original UniKPT has some issues and usage limitations.

| Problem category                                            | Detailed description                                                                                                                                           |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Missing dataset**                                         | Some of the datasets officially included are not in their JSON files (e.g., keypoint-5), so improvements and refinements have been made based on them.         |
| **The number of sub-data images does not match the paper.** | Some datasets have cases with too many or too few images.                                                                                                      |
| **The dataset is not open source.**                         | So far, UniKPT has not been publicly released and cannot be directly downloaded or used.                                                                       |
| **Data path lacks a unified path.**                         | UniKPT has not publicly released the dataset structure used, and the paths in the annotation files are not uniformly completed, making them unusable directly. |
| **Inconsistent labeling format**                            | UniKPT dataset annotation formats are not standardized, including elements like image IDs and category IDs.                                                    |

## 📬 Organize thoughts

## 1. Number the UniKPT sub-datasets and complete the IDs of images, annotations, and categories (fill in 20-digit IDs)

| Serial number | Dataset abbreviation | Complete dataset name | Unified ID prefix | Note                          |
| ------------- | -------------------- | --------------------- | ----------------- | ----------------------------- |
| 01            | 300w                 | 300W-Face             | 01                | Facial landmarks              |
| 02            | AK                   | Animal Kingdom        | 02                | Understanding Animal Behavior |
| 03            | Animalweb            | AnimalWeb             | 03                | animal facial keypoints       |
| 04            | ap10k                | AP-10K                | 04                | Wildlife pose                 |
| 05            | apt36k               | APT-36K               | 05                | Domestic animal pose          |
| 06            | cafusion             | Carfusion             | 06                | Keypoints of the vehicle      |
| 08            | coco                 | COCO                  | 08                | Human keypoints               |
| 09            | humanart             | Human-Art             | 09                | Artistic style human body     |
| 10            | fly                  | Vinegar Fly           | 10                | Fruit fly pose                |
| 11            | locust               | Desert Locust         | 11                | locust pose                   |
| 12            | macaque              | MacaquePose           | 12                | monkey pose                   |
| 13            | mp100                | MP-100                | 13                | Multi-category animal poses   |
| 14            | onehand              | OneHand10K            | 14                | Hand keypoints                |
| 15            | keypoint5            | Keypoint-5            | 15                | rigid body                    |

> ✅ Total: Prefix 07DeepFashion2 dataset cleared, not mentioned in the official paper, and MP100 contains its subset.

## 2. Clean the original UniKPT dataset by removing images without annotations and annotations without images.

### 📊 Statistics by dataset prefix

| prefix | Dataset name   | Number of unlabeled images |
| ------ | -------------- | -------------------------- |
| 02     | Animal Kingdom | 2                          |
| 05     | APT-36K        | 11                         |
| 06     | Carfusion      | 12                         |
| 08     | COCO           | 56,479                     |

> ✅ Total: **56,504 image records** without corresponding annotations. The COCO dataset includes the entire dataset officially. Only the "person" category mentioned by the official is retained.

## 3. Complete the dataset path by prefix (uniform completion)

| prefix | Dataset name  | Unify relative paths           |
| ------ | ------------- | ------------------------------ |
| 01     | 300W-Face     | '300w/images/'                 |
| 05     | APT-36K       | 'apt-36k/AP-36k-patr1/'        |
| 06     | Carfusion     | 'carfusion/images/             |
| 08     | COCO          | 'COCO/train2017/  or /val2017/ |
| 10     | Vinegar Fly   | 'vinegar_fly/images/'          |
| 11     | Desert Locust | 'desert_locust/images/'`       |
| 12     | MacaquePose   | 'macaquepose/v1/images/'       |
| 13     | MP-100        | 'mp100/mp100_images_cc/'`      |
| 14     | OneHand10K    | 'OneHand10K/'                  |
| 15     | Keypoint-5    | ‘keypoint-5/’                  |

### 🔍Usage Instructions：

* Place these datasets in the unified path of `data/` (under the root directory) to use them.

* 08The COCO dataset completes the path by determining whether the coco_url is for train or val.

# Statistics of the newly available dataset after sorting

| Prefix | Dataset name   | images | annotations | categories |
| ------ | -------------- | ------ | ----------- | ---------- |
| 01     | 300W-Face      | 4,437  | 4,437       | 1          |
| 02     | Animal Kingdom | 42,225 | 42,225      | 5          |
| 03     | AnimalWeb      | 22,451 | 22,451      | 1          |
| 04     | AP-10K         | 11,738 | 15,300      | 54         |
| 05     | APT-36K        | 35,472 | 53,134      | 30         |
| 06     | Carfusion      | 32,936 | 63,173      | 1          |
| 08     | COCO2017       | 66,808 | 273,469     | 1          |
| 09     | Human-Art      | 38,000 | 94,331      | 1          |
| 10     | Vinegar Fly    | 1,500  | 1,500       | 1          |
| 11     | Desert Locust  | 700    | 700         | 1          |
| 12     | MacaquePose    | 13,083 | 16,393      | 1          |
| 13     | MP-100         | 16,890 | 18,000      | 100        |
| 14     | OneHand10K     | 11,703 | 11,703      | 1          |
| 15     | Keypoint-5     | 8,649  | 8,649       | 5          |

### ✅Consolidated total and description

* **images**: 306,592

* **annotations**: 625,465

* **categories**: 203

* **Animal Kingdom**: 5 major categories。

* **Carfusion**: Newly added to the dataset, included in the official dataset but not mentioned in the paper。

# Image caption

## Single image information

{
"license": 2,
"file_name": "coco/train2017/000000442128.jpg",
"coco_url": "http://images.cocodataset.org/train2017/000000442128.jpg",
"height": 480,
"width": 640,
"date_captured": "2013-11-24 11:42:32",
"flickr_url": "http://farm4.staticflickr.com/3476/3861179550_f56f85a111_z.jpg",
"id": "08100000000000442128"
},

## Single note information

```
{
  "segmentation": [
    [   ],
    [   ]
  ],
  "num_keypoints": 14,
  "area": 14107.2713,
  "iscrowd": 0,
  "keypoints": [
    368,
    61,
    1,
  ],
  "image_id": "08100000000000391895",
  "bbox": [
    339.88,
    22.16,
    153.88,
    300.73
  ],
  "category_id": "08000000000000000001",
  "id": "08100000000000202758",
  "istrain": "train"
},
```

# Use demo.py

The following code can randomly sample and visualize images, bounding boxes, and keypoints from a COCO-format JSON file:

```python
import os
import json
import cv2
import matplotlib.pyplot as plt
import random
data_root='./data'
def load_json(json_path):
    """Load JSON data"""
    with open(json_path, 'r', encoding='utf-8') as f:
        data = json.load(f)
    return data

def visualize_samples(json_data, n_samples=5):
    """Random selection and visual annotation"""
    sample_images = random.sample(json_data['images'], min(n_samples, len(json_data['images'])))
    sample_anns = []
    for img in sample_images:
        sample_anns.extend([ann for ann in json_data['annotations'] if ann['image_id'] == img['id']])

    for idx, ann in enumerate(sample_anns):
        img_info = next(img for img in json_data['images'] if img['id'] == ann['image_id'])
        full_path = os.path.join(data_root, img_info['file_name'])
        img = cv2.imread(full_path)
        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

        # picture frame
        if 'bbox' in ann:
            x, y, w, h = map(int, ann['bbox'])
            cv2.rectangle(img, (x, y), (x + w, y + h), (0, 255, 0), 2)

        # Draw keypoints
        if 'keypoints' in ann:
            kpts = ann['keypoints']
            for i in range(0, len(kpts), 3):
                x_kpt, y_kpt, v = kpts[i], kpts[i + 1], kpts[i + 2]
                if v > 0:
                    color = (255, 0, 0) if v == 2 else (0, 0, 255)
                    cv2.circle(img, (x_kpt, y_kpt), 5, color, -1)

        plt.figure(figsize=(6, 6))
        plt.imshow(img)
        plt.title(f"Sample {idx + 1}")
        plt.axis('off')
        plt.show()

if __name__ == '__main__':
    json_data = load_json("./***.json")
    visualize_samples(json_data, 3)

```

