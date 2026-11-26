## Data & Artifacts

Large files are hosted on Google Drive:

| Folder | Contents | Link |
|---|---|---|
| `runs/` | Training runs, checkpoints, logs | [Drive](https://drive.google.com/drive/folders/1dZGb3rknsM1ou9C1Evl9Ju0R4sFaW3sz) |
| `processed/` | Cleaned / preprocessed data | [Drive](https://drive.google.com/drive/folders/1IJSA2EdAg4Nq-uzGlHbP739iFXbWz8iR) |

Download each folder and place it in the repo root under the same name.

To download from the command line instead:

```bash
pip install gdown
gdown --folder https://drive.google.com/drive/folders/1dZGb3rknsM1ou9C1Evl9Ju0R4sFaW3sz -O runs
gdown --folder https://drive.google.com/drive/folders/1IJSA2EdAg4Nq-uzGlHbP739iFXbWz8iR -O processed
```
