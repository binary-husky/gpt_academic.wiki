# **Python环境配置方法**

详情请见[README.md](https://github.com/binary-husky/chatgpt_academic/blob/master/README.md)

# **常见问题**

x

## 2 Huggingface的部署
https://huggingface.co/spaces/qingxu98/gpt-academic

## 3 远程部署的指导
https://github.com/binary-husky/chatgpt_academic/wiki/%E8%BF%9C%E7%A8%8B%E9%83%A8%E7%BD%B2%E7%9A%84%E6%8C%87%E5%AF%BC

## 4 关于docker
https://github.com/binary-husky/chatgpt_academic/issues/188

https://github.com/binary-husky/chatgpt_academic/issues/128

## 5 我已经更改了config中的apikey和代理，但却运行后出现：正确的API_KEY是51位……
https://github.com/binary-husky/chatgpt_academic/issues/170

## 6 Gradio
### 关于反病毒盯上gradio
是gradio的公网访问功能调用了frp，和本项目没关系
https://github.com/gradio-app/gradio/issues/3230

报毒的frp是star 60k+的著名项目，同样开源，包括笔者在内的很多人都在用，笔者每台电脑都会装
https://github.com/fatedier/frp

### check网络成功，但运行出现Could not create share link
无关紧要的问题，main.py最后一行改成 share=False
https://github.com/binary-husky/chatgpt_academic/issues/156

