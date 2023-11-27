# Saga 状态机设计器重构

本页记录了有关新 Saga 状态机设计器的功能备忘录。

## 快速原型

- [ ] 状态调色板 (10 个绘图元素)
  
  <img width="130" alt="image" src="https://github.com/seata/seata/assets/32592585/59eb0d3e-3240-4c1c-bea8-e260c6c2a9f9">

- [ ] 绘图工具，比如连接、拉索 等等
  
  <img width="401" alt="image" src="https://github.com/seata/seata/assets/32592585/964a703f-845a-415e-b94f-fde0e46acf72">

- [ ] 绘图特性，比如网格粘贴 (grid snapping), 边路由 (edge routing) 等等

- [ ] 属性编辑

  <img width="218" alt="image" src="https://github.com/seata/seata/assets/32592585/4e7b8e62-7629-4417-994f-3a6ee960b950">

- [ ] 导入导出

  此功能是最重要的功能之一，中间产物应该尽可能向后兼容。因为 10 个绘图元素中包含伪状态 (初始状态)，任务 (service, script)，网关 (Choice)，任务元素 (Catch) 等等，不同的元素可能有不同的处理逻辑，所以这部分涉及到的代码业务逻辑会多一些。

## Features TODO

- [ ] 属性面板
  目前，我们允许用户通过直接编写 JSON 来编辑属性。 然而它是属性编辑的临时解决方案。 更合适的方式应该是属性面板。
  
  <img width="306" alt="image" src="https://github.com/seata/seata/assets/32592585/ce678cd1-5091-457e-b6df-d7df36866dc9">


- [ ] 自动布局

  我们不支持从用户自己编写的原始 JSON 导入到设计器中，因为缺少了额外的坐标信息。我们可以开发自动布局机制，使用户能够在设计器中导入原始 JSON。

- [ ] 验证

  我们可以在导出图表之前进行验证，以便避免解析错误。

- [ ] 模拟

  我们可以像[bpmn token模拟](https://github.com/bpmn-io/bpmn-js-token-simulation)那样对状态机进行模拟。

- [ ] 一键部署

  我们可以在后端开发 Saga 状态机机制的热部署，使用“部署”按钮进行一键部署。