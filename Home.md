# python中一些值得学习的库


1. [y_data_profiling](https://github.com/ydataai/ydata-profiling)，用来对数据集做数据探索，然后可以生成一份可视化报告。

```python
from sklearn.datasets import *
import pandas as pd
from ydata_profiling import ProfileReport

data = load_iris()
df = pd.DataFrame(data=data.data, columns=data.feature_names)
profile = ProfileReport(df, title="Iris Report")
profile.to_file("iris_ydata_profiling.html")
```