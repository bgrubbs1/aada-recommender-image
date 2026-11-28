# aada-recommender-image

Docker image for the AADA recommender (Navy AADA prize challenge submission, November 13, 2026).

GitHub limits files to 100 MB, so the 274 MB image `aada-recommender_1.0.0.tar` is stored as 28 parts in `parts/`.

## Rebuild the image

Download the repository (green **Code** button, then **Download ZIP**, or `git clone`), then from the repository folder:

**Linux / macOS**

```
cat parts/aada-recommender_1.0.0.tar.part* > aada-recommender_1.0.0.tar
sha256sum aada-recommender_1.0.0.tar      # macOS: shasum -a 256 aada-recommender_1.0.0.tar
docker load -i aada-recommender_1.0.0.tar
```

**Windows (PowerShell)**

```
cmd /c "copy /b parts\aada-recommender_1.0.0.tar.part* aada-recommender_1.0.0.tar"
Get-FileHash aada-recommender_1.0.0.tar -Algorithm SHA256
docker load -i aada-recommender_1.0.0.tar
```

The SHA-256 of the rebuilt file must be:

```
80e2604f02633ee9f1f996d62c8216ce4927c2018b682bb7827ffeac9714794b
```

It matches the checksum file in the November 13 submission. The loaded image is tagged `aada-recommender:1.0.0`.

`parts/parts.sha256` lists the SHA-256 of each part.
