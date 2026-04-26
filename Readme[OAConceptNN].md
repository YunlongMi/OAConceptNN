# OAConceptNN

This package consists of the source code of OAConceptNN, which were developed by Dr. Yun-Long Mi and Ms. Meng-Ling Liang 
for active stream learning. One can use them freely (for academic purposes only) at your own risk. 
For other purposes, please contact Dr. Yun-Long Mi directly.

Password:20260426


## Environment Configuration

- Python~=3.10
- tensorflow~=2.10.0
- keras~=2.10

## Data Format

The data in the CSV format file looks like the following:

```text
29.7037,21.3278,1.8359,0
30.4719,5.5551,36.8715,0
33.2494,-3.937,52.1075,0
...
```

## Usage

### Step 1: 
Set the file path in `VS_ConceptNN_DataLoader.py`

```python
train_data = pd.read_csv("../10%training/train[" + repr(loop + 1) + "].csv", delimiter=',', header=None, engine='python');

test_data = pd.read_csv("../10%training/test[" + repr(loop + 1) + "].csv", delimiter=',', header=None, engine='python');
```

### Step 2: 
Set the parameter `epsilon` in `ConceptNN_highTrust_3.py`

```python
simArr = [0.975, 0.98, 0.985, 0.99, 0.995, 1];  # 搜索范围 [0.975, 0.98, 0.985, 0.99, 0.995, 1]
```

### Step 3: Run the following in the project root directory

```bash
python ConceptNN_highTrust_3.py --datasetNames Banknote
```

To run multiple datasets in a single execution:

```bash
python ConceptNN_highTrust_3.py --datasetNames "Banknote,Satimage,usenet2"
```

## For Users

The main parameters are in `ParameterUtils.py`.

The dataset names should be passed to the script via `--datasetNames`, and each name must exactly match the one used in the code.