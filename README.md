# ideal-cluster-python
This project try to solve the challenge about cluster folders with similar photos.
Overview: Image Clustering Engine 🖼️
This script is a visual image clustering tool that organizes thousands of photos into groups based on visual similarity. Here's what it does:

3 Main Stages:
1️⃣ Configuration (Lines 7-14)
PASTA_RAIZ: Source folder with all images
PASTA_DESTINO_FINAL: Where organized folders go
NUM_CLUSTERS: How many groups to create (20 by default)
TAMANHO_LEITURA: Thumbnail size for processing (32×32 pixels)
2️⃣ Feature Extraction (Lines 17-30)
The extrair_caracteristicas() function:

Opens each image and converts it to HSV color space (Hue, Saturation, Value)
Resizes to a small thumbnail (32×32) for speed
Extracts Hue (H) and Saturation (S) data
Doubles the weight of Hue to better distinguish packaging colors
Returns normalized feature vectors (0-1 range)

3️⃣ Processing Pipeline (Lines 32-92)
Step 1: Bulk Reading (Lines 40-61)

Walks through folder structure
Finds .jpg, .jpeg, .png, .webp files
Extracts features from each valid image
Tracks file paths and names
Progress printed every 5,000 files
Step 2: K-means Clustering (Lines 63-71)

Uses MiniBatchKMeans (efficient for large datasets)
Groups images into 20 clusters based on color similarity
Clears memory after clustering
Step 3: File Organization (Lines 73-89)

Creates numbered cluster folders: Cluster_00, Cluster_01, etc.
Copies images to their cluster folder
Renames files with index prefix (00001_image.jpg) to avoid name collisions
Key Design Choices:
✅ HSV color space - Ignores lighting variations
✅ Weighted Hue - Better for package/product colors
✅ MiniBatchKMeans - Handles 42,000+ images efficiently
✅ Copy (not move) - Safe operation, preserves originals
✅ Progress tracking - Every 5,000 files

