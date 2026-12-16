# ClashProxyPool
Uso de nodos de Clash como pool de proxies en Python con conmutación automática.

Active el controlador externo de Clash en el equipo local. Ajuste el puerto de control (9097) y el puerto mixto (7897) según su configuración.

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

Traducción al español basada en la contribución de @webbrain-one.
