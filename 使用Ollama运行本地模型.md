1. 【外部ollama配置】下载ollama:
```url
https://ollama.com/
```

2. 【外部ollama配置】打开powershell，用ollama运行通义千问小模型:
```powershell
ollama run qwen2.5:1.5b
```

3. 【本项目配置】打开本项目的配置 `config.py`，将其中 LLM_MODEL 修改为
```python
# 解释"ollama-"前缀代表自动使用ollama在localhost的默认服务端口，"qwen2.5:1.5b"代表模型名称，和第二步保持一致
LLM_MODEL = "ollama-qwen2.5:1.5b"
```
然后保存即可。

4. 运行本项目，点击界面左上角“更换模型” -> “更换LLM模型/请求源” -> ollama-qwen2.5:1.5b