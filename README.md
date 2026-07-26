# Image Classifier (Fine-Tuned ResNet18)

This lets you fine-tune a pretrained image classification model on your own photos, then use it to classify new images.

## 1. Setup

```bash
pip install -r requirements.txt
```

## 2. Organize your images

Create a `data/` folder like this — one subfolder per class/category, images inside:

```
data/
  train/
    cat/
      img1.jpg
      img2.jpg
      ...
    dog/
      img1.jpg
      ...
  val/
    cat/
      img50.jpg
    dog/
      img50.jpg
```

- `train/` = images the model learns from
- `val/` = images used to check accuracy during training (don't reuse train images here)
- Aim for at least ~50-100 images per class; more helps, but this will work with fewer for a proof of concept.
- A simple 80/20 split between train and val per class works well.

## 3. Train

```bash
python train.py --data_dir data --epochs 10
```

This will:
- Load a ResNet18 model pretrained on ImageNet
- Replace its final layer with one sized for your classes
- Fine-tune only that final layer (fast, works well with small datasets)
- Save the result to `model.pth`

Useful options:
- `--epochs 20` — train longer
- `--batch_size 16` — lower this if you run out of memory
- `--unfreeze` — fine-tune the *entire* network instead of just the last layer (needs more data and time, but can be more accurate)
- `--output my_model.pth` — custom output filename

If you have a GPU, this will automatically use it (much faster). Without a GPU, training on CPU is slower — keep epochs and dataset size modest, or use a cloud GPU (Google Colab has a free tier).

## 4. Use the model to classify a new image

```bash
python predict.py --image path/to/some_photo.jpg --model model.pth
```

This prints the top 3 predicted classes and their confidence percentages.

## How this works

Instead of training a neural network from scratch (which needs millions of images), we start from **ResNet18**, a model already trained on 1.4 million images (ImageNet) that has learned general visual features — edges, textures, shapes, objects. We then "fine-tune" it: freeze the pretrained layers and only train a new final layer to map those learned features onto your specific classes. This works well with much smaller datasets and trains in minutes rather than days.

## Next steps / improvements

- **More data** almost always helps the most — consider ~200+ images/class if accuracy is low
- **Data augmentation** is already included (random crops/flips) to help the model generalize
- **Try a bigger backbone** — swap `resnet18` for `resnet50` in both scripts for better accuracy at the cost of speed
- **Unfreeze more layers** (`--unfreeze`) once you have solid results, to squeeze out more accuracy
