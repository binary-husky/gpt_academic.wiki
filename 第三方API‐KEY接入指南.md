## 如果api-key符合官方格式或azure格式
解释：apikey满足格式 `sk-123456789xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx123456789` 即可

```
API_KEY = 'sk-123456789xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx123456789'
API_URL_REDIRECT = {"https://api.openai.com/v1/chat/completions":"https://xxxx.yyyy.zzzz/v1/chat/completions"}
LLM_MODEL = "gpt-3.5-turbo"
```

## api-key不符合官方格式
解释：apikey不满足官方格式或azure格式

```
API_KEY = 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
API_URL_REDIRECT = {"https://api.openai.com/v1/chat/completions":"https://xxxx.yyyy.zzzz/v1/chat/completions"}
LLM_MODEL = "gpt-3.5-turbo"
CUSTOM_API_KEY_PATTERN = "用于匹配异形APIKEY的正则表达式"
```

## 第三方接入方法1


## 第三方接入方法2


## 第三方接入方法3


## 第三方接入方法4



