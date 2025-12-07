
### Installation
- Python = 3.10.19
- Install CUDA if available (cuda_12.0.r12.0)
- ```pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu126```
- Update setuptools by `pip install --upgrade setuptools`
- Install other dependencies by `pip install -r requirements.txt`
- ```pip install onnxruntime-gpu```

### Manual Inference
```python run.py examples/cap.png --output-dir output/  --model-save-format glb```

### [Demo Video Link](https://youtube.com/shorts/iQoCBpZBxj0)