# crf-reborn

pydensecrf 的重新打包版，只為了解決兩個問題：

1. PyPI 上沒有可安裝的 `pydensecrf`（原始專案只發原始碼，需自備 Cython 0.29.36）
2. 需要 `linux_aarch64` + CPython 3.12 的 wheel

**import 路徑完全沒變**，安裝後仍然是：

```python
import pydensecrf.densecrf as dcrf
from pydensecrf.utils import unary_from_softmax
```

## 建置

```bash
uv build --wheel --python 3.12
```

一定要指定 3.12。用 3.13 會因為 Cython 0.29.36 產生的程式碼與 CPython 3.13 的
`_PyLong_AsByteArray` 簽章不相容而編譯失敗。

## 發佈

```bash
uv publish --index testpypi --token pypi-...
uv publish --token pypi-...
```

## 上游

https://github.com/lucasb-eyer/pydensecrf （MIT）
