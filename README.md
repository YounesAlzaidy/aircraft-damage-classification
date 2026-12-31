# Aircraft damage classification and captioning

Can a model tell a crack from a dent, and does a generated caption describe the same damage? I used a frozen VGG16 image encoder for classification and tested two prompts with [BLIP](https://huggingface.co/Salesforce/blip-image-captioning-base) on the same photograph.

## Classification results

The original five-epoch run classified **42 of 50 test images correctly**. The notebook here is a streamlined implementation. These figures and the plot come from the original run.

| Split | Images | Accuracy |
| --- | ---: | ---: |
| Training | 300 | 87.67% |
| Validation | 96 | 75.00% |
| Test | 50 | 84.00% |

![Training and validation accuracy over five epochs](accuracy.png)

Validation accuracy dipped in epoch four while training accuracy kept rising. With only 50 test images, each mistake changes test accuracy by two percentage points.

## What the captions missed

For a photo labeled *dent*, the first prompt produced “a plane that was sitting on the ground in a field.” The more detailed prompt mentioned “damage to the fuselage of the aircraft.” Neither identified the dent. The captioner sees the image independently and receives no classifier prediction.

## Run locally

Use Python 3.12 in a fresh virtual environment.

```bash
python -m pip install -r requirements.txt
jupyter lab vision.ipynb
```

Run the cells in order. The first run downloads the [aircraft dataset](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/ZjXM4RKxlBK9__ZjHBLl5A/aircraft-damage-dataset-v1.tar), ImageNet weights and BLIP checkpoint. The dataset and project brief come from IBM Skills Network. This small experiment is unsuitable for operational aircraft inspections.
