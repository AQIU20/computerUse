# UI-TARS 持续操作架构详解

## 概述

UI-TARS 实现了一个完整的 **观察-思考-行动** 循环（Observe-Think-Act Loop），能够持续执行操作直到任务完成。核心思想是：**每次循环都重新观察当前状态，基于历史上下文和当前截图，决定下一步操作，直到模型明确表示任务完成**。

## 核心架构

### 1. 执行循环（GUIAgent.run）

这是整个系统的核心，位于 `packages/ui-tars/sdk/src/GUIAgent.ts`：

```typescript
while (true) {
  // 1. 截图获取当前状态
  const snapshot = await operator.screenshot();
  
  // 2. 调用模型，传入：用户指令 + 历史对话 + 当前截图
  const { prediction, parsedPredictions } = await model.invoke({
    conversations: data.conversations,  // 包含历史对话和截图
    images: [snapshot.base64],
    screenContext: { width, height },
  });
  
  // 3. 解析模型输出，提取动作
  // parsedPredictions 包含解析后的动作，如：
  // { action_type: 'click', action_inputs: { point: { x: 100, y: 200 } } }
  
  // 4. 执行动作
  for (const parsedPrediction of parsedPredictions) {
    await operator.execute({
      prediction,
      parsedPrediction,
      screenWidth: width,
      screenHeight: height,
      scaleFactor: snapshot.scaleFactor,
      factors: this.model.factors,
    });
    
    // 5. 检查是否完成
    if (actionType === 'finished') {
      data.status = StatusEnum.END;
      break;  // 退出循环
    }
  }
  
  // 6. 继续下一轮循环（除非已退出）
}
```

### 2. 关键组件

#### 2.1 Operator（操作器）

Operator 负责两个核心功能：

1. **截图** (`screenshot()`): 获取当前屏幕状态
2. **执行动作** (`execute()`): 将模型输出的动作转换为实际的系统操作

```typescript
abstract class Operator {
  // 获取当前屏幕截图
  abstract screenshot(): Promise<ScreenshotOutput>;
  
  // 执行动作（如点击、输入、滚动等）
  abstract execute(params: ExecuteParams): Promise<ExecuteOutput>;
}
```

**示例实现**（NutJS Operator）：
```typescript
// 截图
async screenshot(): Promise<ScreenshotOutput> {
  const grabImage = await screen.grab();
  // 转换为 base64 返回
  return { base64: ..., status: 'success' };
}

// 执行动作
async execute(params: ExecuteParams): Promise<ExecuteOutput> {
  const { parsedPrediction } = params;
  const { action_type, action_inputs } = parsedPrediction;
  
  switch (action_type) {
    case 'click':
      const { point } = action_inputs;
      const { realX, realY } = this.calculateRealCoords(point);
      await mouse.click(Button.LEFT, new Point(realX, realY));
      break;
    case 'type':
      await keyboard.type(action_inputs.content);
      break;
    // ... 其他动作
  }
}
```

#### 2.2 Model（模型接口）

Model 负责调用 LLM/VLM，传入历史对话和当前截图，获取下一步动作：

```typescript
abstract class Model {
  abstract invoke(params: InvokeParams): Promise<InvokeOutput>;
}

// InvokeParams 包含：
// - conversations: 历史对话（包含之前的截图和动作）
// - images: 当前截图
// - screenContext: 屏幕尺寸信息

// InvokeOutput 包含：
// - prediction: 模型的原始文本输出
// - parsedPredictions: 解析后的动作列表
```

**关键点**：
- 模型会看到**完整的历史对话**，包括：
  - 用户初始指令
  - 之前的截图
  - 之前执行的动作
  - 模型的思考过程
- 这样模型能够理解任务进度，决定下一步操作

#### 2.3 Action Parser（动作解析器）

将模型的文本输出解析为结构化动作：

```typescript
// 模型输出示例：
// "Thought: 我需要点击登录按钮
//  Action: click(point='(100, 200)')"

// 解析后：
{
  action_type: 'click',
  action_inputs: {
    point: { x: 100, y: 200 }
  },
  thought: '我需要点击登录按钮'
}
```

### 3. 任务完成的判断

系统通过以下方式判断任务是否完成：

1. **模型明确返回 `finished()` 动作**
   ```typescript
   if (actionType === INTERNAL_ACTION_SPACES_ENUM.FINISHED) {
     data.status = StatusEnum.END;
     break;  // 退出循环
   }
   ```

2. **达到最大循环次数**（防止无限循环）
   ```typescript
   if (loopCnt >= maxLoopCount) {
     data.status = StatusEnum.ERROR;
     break;
   }
   ```

3. **用户手动停止**
   ```typescript
   if (this.isStopped || signal?.aborted) {
     break;
   }
   ```

## 完整流程示例

假设任务："打开记事本，输入'Hello World'，保存"

### 第1轮循环

1. **截图**：获取当前桌面截图
2. **模型推理**：
   - 输入：用户指令 + 当前截图
   - 输出：`click(point='(100, 200)')` // 点击开始菜单
3. **执行**：执行点击操作
4. **继续循环**（因为未完成）

### 第2轮循环

1. **截图**：获取新的屏幕状态（开始菜单已打开）
2. **模型推理**：
   - 输入：用户指令 + 历史对话 + 当前截图
   - 输出：`type(content='notepad\n')` // 输入"notepad"并回车
3. **执行**：输入文本
4. **继续循环**

### 第3轮循环

1. **截图**：记事本已打开
2. **模型推理**：
   - 输出：`type(content='Hello World')`
3. **执行**：输入文本
4. **继续循环**

### 第4轮循环

1. **截图**：记事本中有"Hello World"
2. **模型推理**：
   - 输出：`hotkey(key='Ctrl+S')` // 保存
3. **执行**：按快捷键
4. **继续循环**

### 第5轮循环

1. **截图**：保存对话框
2. **模型推理**：
   - 输出：`finished()` // 任务完成
3. **执行**：检测到 `finished`，退出循环
4. **结束**

## 关键设计要点

### 1. 状态保持

每次循环都会将以下内容添加到对话历史：
- 截图（作为图像消息）
- 模型输出（包含思考和动作）
- 执行结果

这样模型能够：
- 记住之前做了什么
- 理解当前状态
- 规划下一步操作

### 2. 坐标转换

模型输出的坐标通常是**归一化坐标**（0-1000范围），需要转换为**实际屏幕坐标**：

```typescript
// 模型输出：point = { x: 500, y: 300 } (在1000x1000坐标系中)
// 实际屏幕：1920x1080
// 转换：realX = 500 * (1920 / 1000) = 960
```

### 3. 错误处理

- **截图失败**：重试，超过阈值则停止
- **模型调用失败**：重试，超过阈值则停止
- **动作执行失败**：记录错误，继续下一轮（让模型自己处理）

### 4. 暂停/恢复机制

```typescript
pause() {
  this.isPaused = true;
  // 等待恢复信号
}

resume() {
  this.isPaused = false;
  // 继续执行
}
```

## 如何接入到你的应用

### 步骤1：实现 Operator 接口

```typescript
class MyOperator extends Operator {
  async screenshot(): Promise<ScreenshotOutput> {
    // 使用你的截图方法（如 pyautogui.screenshot）
    const img = pyautogui.screenshot();
    return {
      base64: img.tobytes().toString('base64'),
      status: 'success'
    };
  }
  
  async execute(params: ExecuteParams): Promise<ExecuteOutput> {
    const { parsedPrediction } = params;
    const { action_type, action_inputs } = parsedPrediction;
    
    switch (action_type) {
      case 'click':
        const { point } = action_inputs;
        pyautogui.click(point.x, point.y);
        break;
      case 'type':
        pyautogui.typewrite(action_inputs.content);
        break;
      // ... 其他动作
    }
    
    return { status: 'success' };
  }
}
```

### 步骤2：配置 Model

```typescript
const model = new UITarsModel({
  baseURL: 'your-api-endpoint',
  apiKey: 'your-api-key',
  model: 'your-model-name',
});
```

### 步骤3：创建 GUIAgent 并运行

```typescript
const agent = new GUIAgent({
  operator: new MyOperator(),
  model: model,
  maxLoopCount: 50,  // 最大循环次数
  onData: (data) => {
    // 处理执行过程中的数据
    console.log('Status:', data.status);
    console.log('Conversations:', data.conversations);
  },
  onError: (error) => {
    // 处理错误
    console.error('Error:', error);
  },
});

// 运行任务
await agent.run('打开记事本，输入Hello World，保存');
```

### 步骤4：处理模型输出格式

你的 prompt 需要让模型输出类似这样的格式：

```
Thought: 我需要点击登录按钮
Action: click(point='(100, 200)')
```

或者：

```
Thought: 任务已完成
Action: finished()
```

系统会自动解析这些动作并执行。

## 总结

UI-TARS 的核心思想是：

1. **持续循环**：每次循环都重新观察、思考、行动
2. **状态记忆**：通过对话历史保持上下文
3. **模型决策**：让模型决定下一步操作和任务完成
4. **动作执行**：将模型输出转换为实际系统操作

这样就能实现从"单个动作"到"完整任务"的跨越！

