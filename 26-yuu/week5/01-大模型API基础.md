# 大模型 API 基础

  在前面学习的阶段里，已经能用 Python 读写文件、处理列表和字典。从现在开始，我们让程序真正接上大模型：不是打开网页聊天，而是用几行代码把问题发给模型，再把它的回答拿回来。

  这一篇以 **DeepSeek 的 API** 为例。其他厂商（GPT，cloud，通义千问、Kimi、智谱等）大多也提供类似的接口，主要换的是接口地址、密钥和模型名。

## 一、几个常见的概念

### 1.1 API：程序和模型之间的服务窗口

API（Application Programming Interface，应用程序接口）听起来有点玄，其实就是一套约定好的调用方式。

可以把它想成餐厅的服务窗口：你告诉服务员要什么，后厨做好后，服务员把菜端出来。你不需要知道后厨是怎么炒菜的，只要按菜单点单就行。大模型 API 也一样：我们按规定好的格式把消息发过去，再拿回模型生成的回答。

### 1.2 token：模型眼里的“字”

模型不会像我们一样按“字”来读文本，而是先把文本切成一小块一小块，每一块叫一个 **token**。

一个 token 可能是一个完整的字、一个词的一部分，甚至一个标点。不同模型的切法不完全相同，所以不用死记“一个汉字等于几个 token”。写代码时，API 返回的 `usage` 会告诉你这次实际用了多少。

知道 token 主要是因为两件事：**价格按 token 算，模型一次能处理的 token 也有上限。**

### 1.3 上下文窗口：一次能看多少

**上下文窗口**是模型一次请求里能处理的最大 token 数。它包括你发过去的所有内容（system 提示词、历史对话、这一次的问题），也包括模型生成的回答。

可以把它想成一张大小固定的桌子：资料太多就放不下。聊天越聊越长时，token 消耗会增加，最后还可能超过上限报错。后面我们会用清空历史、保留最近几轮、总结旧对话等办法来应对。

### 1.4 模型其实不“记得”你：API 是无状态的

网页版聊天里，模型好像记得你上一句说了什么。其实大多数聊天 API 本身不保存历史：**每一次请求都是独立的。**

它能接上话，是因为聊天程序每一轮都把之前的消息一起发了过去。所以自己写多轮对话时，核心就是维护一个 `messages` 列表，把历史消息不断带上。这一点后面会用代码看得更清楚。

### 1.5 temperature 和幻觉

`temperature` 可以粗略理解为“发挥的稳定程度”。低一些，回答更稳定、更保守；高一些，更发散、更有变化。写工具调用、查资料这类应用时，一般先用默认值或较低的值。

另一个必须认识的词是 **幻觉**：模型很擅长生成“听起来像真的”的文字，但不保证事实正确。遇到重要信息，最好让它给出来源，或者用搜索、RAG（后面会讲）、代码等外部工具核实。

先记住下面这张小表就够了：

| 词 | 一句话解释 |
|---|---|
| API | 程序调用模型的接口 |
| token | 模型处理文本的小单位，也是计费单位 |
| 上下文窗口 | 一次请求里模型最多能看多少 token |
| system / user / assistant | 三种消息角色：规则、用户的话、模型的回复 |
| temperature | 控制回答的随机程度 |
| 幻觉 | 模型一本正经地编造内容 |

## 二、第一次调用：让它回你一句话

### 2.1 申请一个 API Key

打开 DeepSeek 开放平台 <https://platform.deepseek.com/>，按官网提示注册、创建 API Key，并确认账号有可用额度。API Key 一般只在创建时完整显示一次，如果你使用的是中转站的话，可以一直查看自己的 `API KEY`。

> **API Key 就像密码。** 不要发到群里，不要截图给别人，更不要写进要上传 GitHub 的代码。

官方的调用说明可以在这里查：[DeepSeek API 文档：首次调用 API](https://api-docs.deepseek.com/zh-cn/)。

### 2.2 准备一个练习文件夹

新建一个 `llm-first-call` 文件夹，里面最终会有这几个文件：

```text
llm-first-call/
├── .env              # 放你的真实 Key，不提交
├── .env.example      # 给别人看的示例，不放假 Key
├── .gitignore        # 告诉 Git 忽略 .env
└── first_call.py     # 我们的 Python 程序
```

先打开终端，进入这个文件夹，创建虚拟环境并安装依赖：

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install openai python-dotenv
```

macOS 或 Linux 下，激活命令换成：

```bash
source .venv/bin/activate
```

激活成功后，命令行前面会出现 `(.venv)`。`openai` 是 SDK（别人写好的工具包），`python-dotenv` 用来从 `.env` 文件读取密钥。

> [!TIP]
> Windows PowerShell 如果提示“禁止运行脚本”，可以先不激活，直接用 `.venv\Scripts\python.exe first_call.py` 运行；或者只在当前窗口临时执行 `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`，再激活。

### 2.3 把密钥放进 .env

新建 `.env` 文件，写入这一行（把等号后面换成你刚申请的真实 Key）：

```dotenv
DEEPSEEK_API_KEY=sk-你的真实Key
```

再新建 `.env.example`，内容长这样，等号后面留空：

```dotenv
DEEPSEEK_API_KEY=
```

最后新建 `.gitignore`：

```gitignore
.env
.venv/
__pycache__/
```

这样即使以后用 Git 管理这个文件夹，`.env` 也不会被提交。`.env.example` 是给别人的模板，可以放心上传。

### 2.4 第一段真正调用模型的代码

新建 `first_call.py`，写上：

```python
import os

from dotenv import load_dotenv
from openai import OpenAI

# 读取同目录下 .env 里的 DEEPSEEK_API_KEY
load_dotenv()

client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url="https://api.deepseek.com",
)

response = client.chat.completions.create(
    model="deepseek-flash",
    messages=[
        {
            "role": "system",
            "content": "你是一个耐心的编程学习助手，回答尽量简短，必要时举个例子。",
        },
        {
            "role": "user",
            "content": "用一句话解释什么是 AI Agent。",
        },
    ],
    # 示例先关闭 DeepSeek 的思考模式，让输出更直接。
    # 用其他厂商时如果没有这个参数，删掉这一行即可。
    extra_body={"thinking": {"type": "disabled"}},
)

print(response.choices[0].message.content)
```

保存后运行：

```powershell
python first_call.py
```

如果一切正常，你会看到一句类似这样的回答：

```text
AI Agent 是能理解目标、调用工具并根据结果继续行动的程序。
每次的措辞可能略有不同，这是正常的。(下面的图像是我自己弄的ai其调用的结果)
```

![](photo/PixPin_2026-12-20_19-31-38.png)

逐行看几个关键的：

1. `load_dotenv()` 把 `.env` 里的内容读进环境变量，`os.environ[...]` 再把它取出来。
2. `OpenAI(...)` 创建客户端。DeepSeek 兼容 OpenAI 的接口格式，所以可以借用 `openai` 这个 SDK；`base_url` 告诉它请求要发到哪里。
3. `messages` 是我们发给模型的对话。`system` 管规则和角色，`user` 是用户说的话。
4. `response.choices[0].message.content` 是取回答的标准写法：`choices` 是候选回答列表，通常取第一个。

> [!NOTE]
> `extra_body` 和 `deepseek-flash` 是本文所用 DeepSeek 接口的写法。模型名以后可能变化，其他厂商也不一定支持 `thinking` 参数；换平台时以对应官方文档为准。`base_url`、密钥和模型名通常是唯一要改的三处。

### 2.5 第一次运行常见报错

| 你看到的现象 | 可能的原因 | 可以先做什么 |
|---|---|---|
| 未设置 `DEEPSEEK_API_KEY`，或者提示 API key 无效 | `.env` 不在当前目录、变量名拼错、Key 复制多了空格 | 检查文件名和变量名，重新复制 Key |
| 401 Authentication Fails | Key 错了、过期或被删除 | 去开放平台重新生成一个 |
| 402 或提示余额不足 | 账号没有可用额度 | 看平台充值或赠送额度说明 |
| 429 Too Many Requests | 请求太频繁或触发了限额 | 等一会儿，看看平台的限速说明 |
| 400、提示模型不存在 | 模型名写错或已更新 | 查官方“首次调用 API”页面里的当前模型名 |
| 连接超时 | 网络问题或地址写错 | 检查 `base_url`，先试着用浏览器打开官方文档 |

排查时先看报错信息的**最后一行**，通常那里写着真正的原因。看到不认识的错误，把完整的报错贴给 AI 助手，让它逐句解释。

## 三、让对话连续起来

### 3.1 三种消息角色

每次发给模型的是一个消息列表，每条消息都有 `role` 和 `content`：

- `system`：给模型的规则和背景，比如“你是一个耐心的编程老师”“只用中文回答”。它像开场前给助手的说明书。
- `user`：你（用户）说的话。
- `assistant`：模型之前说过的话。

想让模型“记住”上一轮，就要把上一轮的 `assistant` 回复也加进 `messages`，下次一起发过去。下一轮的消息列表大致是这样：

```text
system     你的规则
user       第一轮问题
assistant  第一轮回答
user       第二轮问题
assistant  第二轮回答
user       第三轮问题
...
```

### 3.2 多轮聊天小程序

把下面的代码保存成 `chat_cli.py`，放在同一个目录：

```python
import os

from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url="https://api.deepseek.com",
)

def ask(messages):
    response = client.chat.completions.create(
        model="deepseek-flash",
        messages=messages,
        extra_body={"thinking": {"type": "disabled"}},
    )
    return response.choices[0].message.content or "", response.usage

messages = [
    {"role": "system", "content": "你是一个耐心的编程学习助手，回答简洁，必要时给出例子。"}
]

while True:
    question = input("\n你：").strip()

    if question == "/exit":
        break
    if question == "/clear":
        messages = messages[:1]   # 只留下开头的 system 规则
        print("已清空对话历史。")
        continue
    if not question:
        continue

    messages.append({"role": "user", "content": question})
    reply, usage = ask(messages)
    print(f"AI：{reply}")
    print(f"[本轮 token：输入 {usage.prompt_tokens}，输出 {usage.completion_tokens}]")
    messages.append({"role": "assistant", "content": reply})
```

运行 `python chat_cli.py` 后试着连续问两句话，比如先问“Python 的列表是什么？”，再问“它和字典有什么区别？”。第二句里你并没有重复第一句，但模型能接上，因为程序把完整历史都带上了。

输入 `/clear` 可以清空历史，输入 `/exit` 退出。

![image-20261220193700740](photo/PixPin_2026-12-20_19-36-36.png)

> [!IMPORTANT]
> 每轮调用都别忘了 `messages.append({"role": "assistant", "content": reply})`。少了这一步，下一轮模型就看不到自己刚才说了什么。

### 3.3 历史为什么不能无限变长

每一次请求，模型都要重新读一遍整个 `messages`。聊了 10 轮，第 11 次请求就会把前面 20 条消息一起带上。这带来两个问题：

1. **更贵**：输入 token 会越来越多；
2. **可能超限**：超过上下文窗口后，请求会报错。

入门阶段可以先这样做：

- 不聊了就输入 `/clear`；
- 只保留 system 和最近 5～10 轮对话；
- 当历史太长时，让模型把旧对话总结成一小段，再只保留摘要和最近几轮（这一步可以作为你的进阶练习）。

## 四、流式输出：像打字机一样显示

前面的程序要等整段回答生成完才一次性打印出来。**流式输出**则是边生成边返回，用起来更像网页版聊天。

只需要给请求加上 `stream=True`：

```python
stream = client.chat.completions.create(
    model="deepseek-flash",
    messages=[
        {"role": "user", "content": "用三句话解释什么是上下文窗口。"}
    ],
    stream=True,
    extra_body={"thinking": {"type": "disabled"}},
)

reply = ""
for chunk in stream:
    if not chunk.choices:
        continue
    piece = chunk.choices[0].delta.content
    if piece:
        reply += piece
        print(piece, end="", flush=True)

print()   # 最后补一个换行
```

和普通调用相比，返回的不再是一条完整回答，而是一个个 `chunk`（小片段）。`delta.content` 是这一片新增的文字，`end=""` 让文字不换行，`flush=True` 让它立刻显示出来。

如果要把流式输出放进多轮程序，记得像上面这样用 `reply` 把每一片收集起来，循环结束后再 `messages.append({"role": "assistant", "content": reply})`。不要只保存最后一片。

## 五、把 Key 和花费管好

1. **永远不要把 Key 写进要上传的代码。** 放到 `.env`，并把 `.env` 加进 `.gitignore`。
2. **提交前看一眼 `git status`。** 确认 `.env`、密钥文件没有被列出来。
3. **万一泄露，立刻作废并重新生成。** 只删掉某次提交还不够——Git 历史里可能仍然能看到旧 Key。
4. **不要在网页前端或小程序里直接放 Key。** 别人打开页面就能看到。正确做法是让请求先经过你自己的后端，再由后端调用模型。
5. **在平台设置用量提醒或限额**，先用便宜的模型和短对话练习，经常打印 `usage` 看看情况，不要写无限循环疯狂调用。

## 六、常见的一些问题

**问：模型每次都说得不太一样，是不是出错了？**

不一定。模型生成文字带有随机采样，措辞不同很正常。只要意思对、事实对，就不用担心。

**问：我上一轮已经告诉它名字了，为什么下一轮它忘了？**

先检查下一轮请求的 `messages` 里有没有带上上一轮的全部消息。API 本身是无状态的，不替我们保存。

**问：`message.content` 可能是空的吗？**

有可能。比如模型决定调用工具时，它没有写正式回答，`content` 可能为空。下一篇讲工具调用时就会遇到这种情况。现在写 `content or ""` 可以先避免打印出 `None`。

**问：我可以不装 `openai`，直接用 `requests` 发请求吗？**

可以。底层就是 HTTP 请求。不过入门时用 SDK 更省事，它帮我们处理了很多格式细节。

**问：一定要用 DeepSeek 吗？**

不一定。这只是例子。换别家时，照它的文档改 `base_url`、环境变量名和模型名，并留意它是否支持 `extra_body` 这类参数。
