
> 注意！
>
> **高危设置**! 常规情况下不要修改! 通过修改以下设置，您将把您的API-KEY和对话隐私**完全暴露**给您设定的中间人！
>
> 注意！

# 一、格式解释

### 1. 如果api-key符合官方格式或azure格式
解释：apikey满足openai或者azure官方格式

```python
LLM_MODEL = "gpt-3.5-turbo"
API_KEY = 'sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
API_URL_REDIRECT = {"https://api.openai.com/v1/chat/completions":"https://xxxx.yyyy.zzzz/v1/chat/completions"}
# 极少数情况下，openai的官方KEY需要伴随组织编码（格式如org-xxxxxxxxxxxxxxxxxxxxxxxx）使用
API_ORG = ""
```
有些官方key是API_KEY = "sess-wg61ZafYHpNz7FFwIH7HGZlbVqUVaeV5tatHCWpl"格式的, 这样的APIKEY可以通过修改CUSTOM_API_KEY_PATTERN实现兼容：
```python
LLM_MODEL = "gpt-3.5-turbo"
API_KEY = 'sess-wg61ZafYHpNz7FFwIH7HGZlbVqUVaeV5tatHCWpl'
CUSTOM_API_KEY_PATTERN = r"sess-[a-zA-Z0-9]{40}"
API_URL_REDIRECT = {"https://api.openai.com/v1/chat/completions":"https://xxxx.yyyy.zzzz/v1/chat/completions"}
```

### 2. 如果api-key不符合官方格式
解释：apikey不满足官方格式或azure格式

```python
LLM_MODEL = "gpt-3.5-turbo"

API_KEY = 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
CUSTOM_API_KEY_PATTERN = "用于匹配异形APIKEY的正则表达式"
API_URL_REDIRECT = {"https://api.openai.com/v1/chat/completions":"https://xxxx.yyyy.zzzz/v1/chat/completions"}
```

# 二、举例

### 例. 第三方接口 aihubmix

```python
LLM_MODEL = "gpt-4-vision-preview"
API_KEY = 'sk-LE3UOWZlIEJgQb5x6c23Fb72083d4256A4A3162e70Fb861c'
API_URL_REDIRECT = {"https://api.openai.com/v1/chat/completions": "https://orisound.cn/v1/chat/completions"}
```

### 例. 第三方接口 API2D

```python
LLM_MODEL = "gpt-3.5-turbo"

API_KEY = 'fk195831-IaP9Pa3WaaCMUIbQwVX6MaSiyawqybyS'
CUSTOM_API_KEY_PATTERN = "fk[a-zA-Z0-9]{6}-[a-zA-Z0-9]{32}$"
API_URL_REDIRECT = {"https://api.openai.com/v1/chat/completions":"https://openai.api2d.net/v1/chat/completions"}
```

### 例：第三方接口 fakeopen

```python
API_KEY                = "fk-77ZFXnp2DMjJm9609uI54zNwFrzqf77-UM1kAHIhoqk"
CUSTOM_API_KEY_PATTERN = "fk-77ZFXnp2DMjJm9609uI54zNwFrzqf77-UM1kAHIhoqk"
API_URL_REDIRECT = {"https://api.openai.com/v1/chat/completions": "https://ai.fakeopen.com/v1/chat/completions"}
```


### 例. 第三方接口 zeroai

```python
LLM_MODEL = "gpt-3.5-turbo"

API_KEY = 'sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
API_URL_REDIRECT = {"https://api.openai.com/v1/chat/completions": "https://api.zeroai.link/v1/chat/completions"}
```



### 特例. ChatGPT-to-API

接入ChatGPT-to-API （需要将模型切换到chatgpt_website）
```python
LLM_MODEL = "chatgpt_website"
API_URL_REDIRECT = {"https://api.openai.com/v1/chat/completions": "http://127.0.0.1:18080/v1/chat/completions"}
```

P.S. ChatGPT-to-API 的运行方法如下
```bash
$ git clone https://github.com/acheong08/ChatGPT-to-API.git && cd ChatGPT-to-API && go build
# Create the following configuration files and adjust their content according to your environment:
$ cat accounts.txt 
username:password
$ cat proxies.txt 
socks5://127.0.0.1:18890
$ SERVER_PORT=18080 ./freechatgpt
```


