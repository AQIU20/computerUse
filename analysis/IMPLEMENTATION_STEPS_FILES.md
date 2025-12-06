# 实现步骤对应的代码文件

按照文档中的实现步骤，以下是每个步骤对应的核心代码文件：

## 步骤1：实现 Operator 接口

### 核心接口定义
**文件**: `packages/ui-tars/sdk/src/types.ts`
- **第66-73行**: `Operator` 抽象类定义
  ```typescript
  export abstract class Operator extends BaseOperator {
    abstract screenshot(): Promise<ScreenshotOutput>;
    abstract execute(params: ExecuteParams): Promise<ExecuteOutput>;
  }
  ```

### 参考实现示例

#### 示例1：NutJS Operator（桌面操作）
**文件**: `multimodal/gui-agent/operator-nutjs/src/NutJSOperator.ts`
- **第30-363行**: 完整的 Operator 实现
- **第79-114行**: `screenshot()` 方法实现
- **第116-125行**: `execute()` 方法入口
- **第127-272行**: `singleActionExecutor()` 各种动作的具体实现

#### 示例2：Browser Operator（浏览器操作）
**文件**: `multimodal/gui-agent/operator-browser/src/browser-operator.ts`
- **第28-755行**: 浏览器版本的 Operator 实现
- **第217-230行**: `execute()` 方法
- **第237-307行**: `singleActionExecutor()` 各种浏览器动作实现

#### 示例3：桌面应用中的 NutJS Operator
**文件**: `apps/ui-tars/src/main/agent/operator.ts`
- **第20-105行**: `NutJSElectronOperator` 继承自 NutJSOperator

#### 示例4：远程计算机 Operator
**文件**: `apps/ui-tars/src/main/remote/operators.ts`
- **第22-356行**: `RemoteComputerOperator` 远程操作实现

### 你需要实现的关键方法

1. **`screenshot()`**: 
   - 位置：你的 Operator 类中
   - 功能：截图并返回 base64 编码的图片
   - 参考：`multimodal/gui-agent/operator-nutjs/src/NutJSOperator.ts:79-114`

2. **`execute()`**: 
   - 位置：你的 Operator 类中
   - 功能：执行解析后的动作
   - 参考：`multimodal/gui-agent/operator-nutjs/src/NutJSOperator.ts:116-125`

---

## 步骤2：配置 Model

### Model 接口定义
**文件**: `packages/ui-tars/sdk/src/types.ts`
- **第75-77行**: `Model` 抽象类定义
  ```typescript
  export abstract class Model extends BaseModel<InvokeParams, InvokeOutput> {
    abstract invoke(params: InvokeParams): Promise<InvokeOutput>;
  }
  ```

### UITarsModel 实现
**文件**: `packages/ui-tars/sdk/src/Model.ts`
- **第52-362行**: `UITarsModel` 类的完整实现
- **第40-43行**: `UITarsModelConfig` 配置接口
- **第276-361行**: `invoke()` 方法实现（调用 LLM/VLM）

### 配置示例
**文件**: `apps/ui-tars/src/main/services/runAgent.ts`
- **第168-189行**: 如何配置 Model
  ```typescript
  let modelConfig: UITarsModelConfig = {
    baseURL: settings.vlmBaseUrl,
    apiKey: settings.vlmApiKey,
    model: settings.vlmModelName,
    useResponsesApi: settings.useResponsesApi,
  };
  ```

### CLI 使用示例
**文件**: `packages/ui-tars/cli/src/cli/start.ts`
- **第131-137行**: 创建 Model 配置
  ```typescript
  const guiAgent = new GUIAgent({
    model: {
      baseURL: config.baseURL,
      apiKey: config.apiKey,
      model: config.model,
      useResponsesApi: config.useResponsesApi,
    },
    // ...
  });
  ```

---

## 步骤3：创建 GUIAgent 并运行

### GUIAgent 核心实现
**文件**: `packages/ui-tars/sdk/src/GUIAgent.ts`
- **第39-605行**: `GUIAgent` 类的完整实现
- **第66-493行**: `run()` 方法 - **这是核心执行循环！**
  - **第130行**: `while (true)` 主循环开始
  - **第185-189行**: 截图
  - **第267-300行**: 调用模型
  - **第352-422行**: 执行动作
  - **第414-421行**: 判断是否完成（`finished` 动作）

### GUIAgent 配置接口
**文件**: `packages/ui-tars/sdk/src/types.ts`
- **第86-109行**: `GUIAgentConfig` 配置接口定义

### 实际使用示例

#### 示例1：桌面应用中的使用
**文件**: `apps/ui-tars/src/main/services/runAgent.ts`
- **第197-231行**: 创建 GUIAgent 实例
- **第242-251行**: 调用 `run()` 方法

#### 示例2：CLI 中的使用
**文件**: `packages/ui-tars/cli/src/cli/start.ts`
- **第131-154行**: 创建 GUIAgent 并运行
- **第156行**: `await guiAgent.run(answers.instruction)`

#### 示例3：IPC 路由（Electron 主进程）
**文件**: `apps/ui-tars/src/main/ipcRoutes/agent.ts`
- **第44-60行**: `runAgent` 路由处理
- **第61-88行**: 暂停、恢复、停止操作

---

## 步骤4：处理模型输出格式（Action Parser）

### Action Parser 核心实现
**文件**: `packages/ui-tars/action-parser/src/actionParser.ts`
- **第61-90行**: `actionParser()` 主函数
- **第92-331行**: `parseActionVlm()` 解析模型输出的文本

### 解析逻辑
**文件**: `packages/ui-tars/action-parser/src/actionParser.ts`
- **第102-261行**: 解析各种动作格式
  - 支持的动作类型：`click`, `type`, `hotkey`, `scroll`, `drag`, `finished` 等
  - 解析坐标、参数等

### 在 Model 中的使用
**文件**: `packages/ui-tars/sdk/src/Model.ts`
- **第338-345行**: 调用 actionParser 解析模型输出
  ```typescript
  const { parsed: parsedPredictions } = actionParser({
    prediction,
    factor: this.factors,
    screenContext,
    scaleFactor,
    modelVer: uiTarsVersion,
  });
  ```

### 系统 Prompt 定义
**文件**: `packages/ui-tars/sdk/src/constants.ts`
- **第12-36行**: `SYSTEM_PROMPT` 默认系统提示词
- **第38-53行**: `SYSTEM_PROMPT_TEMPLATE` 模板
- **第55-66行**: `DEFAULT_ACTION_SPACES` 默认动作空间定义
- **第74-79行**: `INTERNAL_ACTION_SPACES_ENUM` 内部动作枚举（包括 `FINISHED`）

---

## 完整执行流程对应的文件

### 1. 初始化阶段
- **创建 Operator**: 你的实现文件
- **创建 Model**: `packages/ui-tars/sdk/src/Model.ts`
- **创建 GUIAgent**: `packages/ui-tars/sdk/src/GUIAgent.ts:53-64`

### 2. 执行循环（核心）
**文件**: `packages/ui-tars/sdk/src/GUIAgent.ts:130-433`

**循环中的关键步骤**：

1. **截图** (第185行)
   - 调用: `operator.screenshot()`
   - 你的 Operator 实现

2. **调用模型** (第267-300行)
   - 调用: `model.invoke()`
   - 实现: `packages/ui-tars/sdk/src/Model.ts:276-361`

3. **解析动作** (第338-345行，在 Model.invoke 中)
   - 调用: `actionParser()`
   - 实现: `packages/ui-tars/action-parser/src/actionParser.ts:61-90`

4. **执行动作** (第383-407行)
   - 调用: `operator.execute()`
   - 你的 Operator 实现

5. **判断完成** (第414-421行)
   - 检查: `actionType === 'finished'`
   - 定义: `packages/ui-tars/sdk/src/constants.ts:78`

### 3. 错误处理
**文件**: `packages/ui-tars/sdk/src/GUIAgent.ts`
- **第434-453行**: try-catch 错误处理
- **第527-600行**: `guiAgentErrorParser()` 错误解析

---

## 快速参考：关键文件路径

```
packages/ui-tars/sdk/src/
├── GUIAgent.ts          # 核心执行循环（步骤3）
├── Model.ts             # Model 实现（步骤2）
├── types.ts             # 接口定义（步骤1、2、3）
└── constants.ts         # 常量定义（步骤4）

packages/ui-tars/action-parser/src/
└── actionParser.ts      # 动作解析器（步骤4）

multimodal/gui-agent/operator-nutjs/src/
└── NutJSOperator.ts     # Operator 实现示例（步骤1）

apps/ui-tars/src/main/services/
└── runAgent.ts          # 实际使用示例（步骤3）
```

---

## 学习建议

1. **先看核心循环**: `packages/ui-tars/sdk/src/GUIAgent.ts:130-433`
2. **再看 Operator 示例**: `multimodal/gui-agent/operator-nutjs/src/NutJSOperator.ts`
3. **理解 Model 调用**: `packages/ui-tars/sdk/src/Model.ts:276-361`
4. **学习动作解析**: `packages/ui-tars/action-parser/src/actionParser.ts`

按照这个顺序阅读代码，你就能完全理解整个持续操作的实现机制！

