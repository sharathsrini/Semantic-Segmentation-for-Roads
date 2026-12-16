<p align="center"><img src="assets/banner.svg" width="100%" alt="Semantic Segmentation for Roads: FCN road segmentation, extended toward Cityscapes classes"></p>

A second take on road segmentation. The root of the repo is my FCN for the KITTI road dataset (the tidier version is [Road Segmentation on KITTI](https://github.com/sharathsrini/Semantic-Segmentation-for-Kitti-Dataset)). The `Road-Semantic-Segmentation-master/` folder is a reference implementation I studied for going beyond road and not-road to the full set of Cityscapes classes: cars, people, buildings, sky.

### From two classes to many

```mermaid
flowchart LR
    I["Street image"] --> E["VGG16 encoder"]
    E --> D["FCN decoder<br/>skip connections"]
    D --> K(["KITTI: road / not road"])
    D --> C(["Cityscapes: road, car,<br/>person, building, sky ..."])
```

<table>
<tr><td width="80%" align="center"><img src="Road-Semantic-Segmentation-master/readme_img/cityscapes_1.png" width="100%" alt="Multi-class output on a Cityscapes street (reference implementation)"><br><sub>Multi-class output on a Cityscapes street (reference implementation)</sub></td></tr>
</table>

### Files

| File | What it is |
|---|---|
| [`main.py`](main.py) | My FCN-8 for KITTI road segmentation |
| [`helper.py`](helper.py), [`project_tests.py`](project_tests.py) | Udacity starter helpers and tests |
| [`Road-Semantic-Segmentation-master/`](Road-Semantic-Segmentation-master) | Reference implementation with Cityscapes notebooks, kept for study |

### Run it

```bash
pip install tensorflow numpy scipy tqdm
# put data_road from the KITTI road benchmark in data/
python main.py
```

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
