# ClashProxyPool
在python中使用clash节点作为代理池，自动切换

在本机启用 Clash 外部控制。以下示例使用本机控制端口 9097 和混合端口 7897，请按实际配置调整。

```python
from clash_proxy_pool import ClashProxyPool

pool = ClashProxyPool(
    clash_api="http://127.0.0.1:9097",
    secret=None, proxy_port=7897, max_fail=3,
    proxy_server="127.0.0.1"
)

response = pool.request(
    "GET",
    "https://www.baidu.com",
    headers={
        "user-agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/136.0.0.0 Safari/537.36 Edg/136.0.0.0"
    }
)
print(response)
```
