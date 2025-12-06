# 简化实现示例：如何实现持续操作

基于 UI-TARS 的架构，这里是一个最简化的实现示例，展示如何实现持续操作。

## 核心代码结构

```python
import pyautogui
import base64
from PIL import Image
import io
from openai import OpenAI

class SimpleComputerUseAgent:
    def __init__(self, api_key, model_name="gpt-4o"):
        self.client = OpenAI(api_key=api_key)
        self.model_name = model_name
        self.conversation_history = []
        self.max_loops = 50
        
    def screenshot(self):
        """截图并转换为base64"""
        img = pyautogui.screenshot()
        buffer = io.BytesIO()
        img.save(buffer, format='PNG')
        img_bytes = buffer.getvalue()
        img_base64 = base64.b64encode(img_bytes).decode('utf-8')
        return img_base64
    
    def execute_action(self, action_type, action_inputs):
        """执行动作"""
        if action_type == 'click':
            x = action_inputs['x']
            y = action_inputs['y']
            button = action_inputs.get('button', 'left')
            pyautogui.click(x, y, button=button)
            
        elif action_type == 'type':
            content = action_inputs['content']
            pyautogui.typewrite(content)
            
        elif action_type == 'hotkey':
            keys = action_inputs['keys']
            pyautogui.hotkey(*keys.split('+'))
            
        elif action_type == 'scroll':
            x = action_inputs.get('x', pyautogui.size()[0] // 2)
            y = action_inputs.get('y', pyautogui.size()[1] // 2)
            clicks = action_inputs.get('clicks', 3)
            pyautogui.scroll(clicks, x=x, y=y)
            
        elif action_type == 'finished':
            return True  # 任务完成
            
        return False
    
    def parse_action(self, response_text):
        """解析模型输出，提取动作"""
        # 简单的解析逻辑（实际应该用更robust的方法）
        import re
        
        # 查找 Action: 后面的内容
        action_match = re.search(r'Action:\s*(.+)', response_text)
        if not action_match:
            return None
            
        action_str = action_match.group(1).strip()
        
        # 解析 click(x=100, y=200, button='right')
        if action_str.startswith('click'):
            match = re.search(r'click\(x=(\d+),\s*y=(\d+)(?:,\s*button=[\'"](.+?)[\'"])?\)', action_str)
            if match:
                return {
                    'action_type': 'click',
                    'action_inputs': {
                        'x': int(match.group(1)),
                        'y': int(match.group(2)),
                        'button': match.group(3) or 'left'
                    }
                }
        
        # 解析 type(content='Hello')
        elif action_str.startswith('type'):
            match = re.search(r"type\(content=['\"](.+?)['\"]\)", action_str)
            if match:
                return {
                    'action_type': 'type',
                    'action_inputs': {
                        'content': match.group(1)
                    }
                }
        
        # 解析 hotkey(keys='ctrl+s')
        elif action_str.startswith('hotkey'):
            match = re.search(r"hotkey\(keys=['\"](.+?)['\"]\)", action_str)
            if match:
                return {
                    'action_type': 'hotkey',
                    'action_inputs': {
                        'keys': match.group(1)
                    }
                }
        
        # 解析 finished()
        elif action_str.startswith('finished'):
            return {
                'action_type': 'finished',
                'action_inputs': {}
            }
        
        return None
    
    def call_model(self, instruction, screenshot_base64):
        """调用模型获取下一步动作"""
        # 构建消息
        messages = [
            {
                "role": "system",
                "content": """你是一个GUI自动化助手。你需要根据用户指令和当前屏幕截图，决定下一步操作。

输出格式：
Thought: 你的思考过程
Action: 动作名称(参数)

可用动作：
- click(x=100, y=200, button='left'|'right')  # 点击坐标
- type(content='文本')  # 输入文本
- hotkey(keys='ctrl+s')  # 快捷键
- scroll(x=100, y=200, clicks=3)  # 滚动
- finished()  # 任务完成

注意：
- 坐标是屏幕像素坐标
- 如果任务完成，必须调用 finished()
- 每次只执行一个动作，然后等待下一轮"""
            },
            {
                "role": "user",
                "content": [
                    {
                        "type": "text",
                        "text": f"任务：{instruction}\n\n请根据当前屏幕截图，决定下一步操作。"
                    },
                    {
                        "type": "image_url",
                        "image_url": {
                            "url": f"data:image/png;base64,{screenshot_base64}"
                        }
                    }
                ]
            }
        ]
        
        # 添加历史对话
        messages.extend(self.conversation_history)
        
        # 调用模型
        response = self.client.chat.completions.create(
            model=self.model_name,
            messages=messages,
            max_tokens=500
        )
        
        response_text = response.choices[0].message.content
        return response_text
    
    def run(self, instruction):
        """主循环：持续执行直到任务完成"""
        print(f"开始执行任务：{instruction}")
        
        loop_count = 0
        
        while loop_count < self.max_loops:
            loop_count += 1
            print(f"\n=== 第 {loop_count} 轮循环 ===")
            
            # 1. 截图
            print("正在截图...")
            screenshot_base64 = self.screenshot()
            
            # 2. 调用模型
            print("正在调用模型...")
            response_text = self.call_model(instruction, screenshot_base64)
            print(f"模型响应：\n{response_text}")
            
            # 3. 保存到历史
            self.conversation_history.append({
                "role": "assistant",
                "content": response_text
            })
            
            # 4. 解析动作
            action = self.parse_action(response_text)
            if not action:
                print("无法解析动作，继续下一轮...")
                continue
            
            print(f"解析到动作：{action['action_type']}")
            
            # 5. 执行动作
            if action['action_type'] == 'finished':
                print("任务完成！")
                break
            
            print(f"执行动作：{action}")
            self.execute_action(action['action_type'], action['action_inputs'])
            
            # 6. 等待一下，让界面响应
            import time
            time.sleep(1)
        
        if loop_count >= self.max_loops:
            print(f"达到最大循环次数 ({self.max_loops})，停止执行")


# 使用示例
if __name__ == "__main__":
    agent = SimpleComputerUseAgent(
        api_key="your-api-key",
        model_name="gpt-4o"
    )
    
    # 执行任务
    agent.run("打开记事本，输入'Hello World'，保存")
```

## 关键点说明

### 1. 持续循环的核心

```python
while loop_count < self.max_loops:
    # 1. 截图
    screenshot = self.screenshot()
    
    # 2. 调用模型（传入历史 + 当前截图）
    response = self.call_model(instruction, screenshot)
    
    # 3. 解析动作
    action = self.parse_action(response)
    
    # 4. 执行动作
    if action['action_type'] == 'finished':
        break  # 任务完成，退出循环
    else:
        self.execute_action(action)
    
    # 5. 继续下一轮
```

### 2. 历史对话的重要性

每次调用模型时，都要传入历史对话：

```python
messages = [
    system_message,
    current_user_message_with_screenshot,
    *self.conversation_history  # 历史对话
]
```

这样模型能够：
- 记住之前做了什么
- 理解任务进度
- 决定下一步操作

### 3. 任务完成的判断

模型需要明确返回 `finished()` 动作：

```python
if action['action_type'] == 'finished':
    break  # 退出循环
```

### 4. Prompt 设计要点

你的 prompt 应该：

1. **明确输出格式**：
   ```
   Thought: ...
   Action: ...
   ```

2. **列出可用动作**：
   ```
   - click(x, y, button)
   - type(content)
   - finished()
   ```

3. **强调任务完成**：
   ```
   如果任务完成，必须调用 finished()
   ```

4. **每次只执行一个动作**：
   ```
   每次只执行一个动作，然后等待下一轮
   ```

## 进阶优化

### 1. 更好的动作解析

使用更robust的解析方法，比如：
- 使用正则表达式
- 使用 AST 解析
- 使用 JSON 格式输出

### 2. 错误处理

```python
try:
    action = self.parse_action(response)
    if action:
        self.execute_action(action)
except Exception as e:
    print(f"执行失败：{e}")
    # 继续下一轮，让模型自己处理
```

### 3. 状态验证

在执行动作后，可以验证状态是否改变：

```python
# 执行前截图
before = self.screenshot()

# 执行动作
self.execute_action(action)

# 等待
time.sleep(0.5)

# 执行后截图
after = self.screenshot()

# 如果状态没变，可能需要重试
if before == after:
    print("警告：状态未改变")
```

### 4. 多动作序列

如果模型一次返回多个动作，可以按顺序执行：

```python
actions = self.parse_actions(response)  # 返回动作列表
for action in actions:
    self.execute_action(action)
    time.sleep(0.3)  # 动作之间稍作延迟
```

## 总结

实现持续操作的关键：

1. **循环结构**：while 循环持续执行
2. **状态观察**：每次循环都截图
3. **模型决策**：让模型决定下一步
4. **动作执行**：将模型输出转换为实际操作
5. **完成判断**：模型明确返回 finished()

这样就能实现从"单个动作"到"完整任务"的跨越！

