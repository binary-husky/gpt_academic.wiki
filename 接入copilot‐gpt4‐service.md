# 接入copilot-gpt4-service

- 步骤1：一键部署copilot-gpt4-service

```
docker run -d --name copilot-gpt4-service -e COPILOT_TOKEN=把你的Token填到这里 --restart always --net=host aaamoon/copilot-gpt4-service:latest
```

- 步骤2：配置config.py

```
API_KEY = 'sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
LLM_MODEL = "gpt-4"
API_URL_REDIRECT = {
    "https://api.openai.com/v1/chat/completions": "http://127.0.0.1:8080/v1/chat/completions"
}
```


- 步骤3：没有了

# Related Issue

https://github.com/binary-husky/gpt_academic/issues/1629