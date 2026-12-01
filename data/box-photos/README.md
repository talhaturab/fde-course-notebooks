# Box photos (Week 4 Day 2)

384 photos of 29 flat cardboard box blanks of one printed design, photographed in a packaging factory: 14 boxes passed as good (167 photos) and 15 rejected as bad (217 photos). `labels.csv` lists each file with `label` (1 = bad), `box` (the box's number: split on this, never on the photo), `camera`, `position` and `place` (`chao` = floor, `b1` and `b2` = two conveyor belts).

**Source and credit.** These are changed copies of photos from *Cardboard Box Anomaly Detection* by Gabriel8, published on Hugging Face at https://huggingface.co/datasets/Gabriel8/cardboard-box-anomaly-detection (the photos were taken at Ondupress Embalagens, as that page credits).

**Licence.** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0): https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode . The files in this folder are shared under the same licence. It covers this folder only; the rest of this repository keeps its own terms.

**What was changed.** Each photo was turned upright, shrunk whole to 224 x 224 pixels and saved again as a JPEG with nothing in its header (the originals carry GPS positions and phone models; these copies do not). Only the boxes of one printed design are included: 169 photos of 14 other products, all of them rejected boxes, were left out, because with them a model can score well by recognising the product. The original train and test folders were merged. The script that made the copies is `scripts/course/w4d2-shrink.py` in the course's repository.
