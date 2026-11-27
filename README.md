

## Training & Testing
### train
1. Clone the repo.;
```
git clone https://github.com/langxiaohan1023/ema.git
```
2. Put the data in './ema/data';

3. Train the model;
```
cd ema
python code/train.py --dataset_name LA --labelnum 8  --gpu 0
python code/train.py --dataset_name LA --labelnum 16 --gpu 0
```

### Testing

To test the trained model:

```python
cd ema
python code/eval.py --dataset_name LA --output_dir ./your_log_dir/  --gpu 0
```
### Requirements

The recommend python and package version:

- python>=3.10.0
- pytorch>=1.13.1
## Questions
If any questions, feel free to contact me at 1551332958@qq.com.
