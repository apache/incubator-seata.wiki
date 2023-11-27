# Saga state machine designer refactoring

This page documents the design memo and implementation plan about the new Saga state machine designer.

## Fast Prototyping

- [ ] state palette (10 in total)
  
  <img width="130" alt="image" src="https://github.com/seata/seata/assets/32592585/59eb0d3e-3240-4c1c-bea8-e260c6c2a9f9">

- [ ] drawing tools like connection, lasso, etc.
  
  <img width="401" alt="image" src="https://github.com/seata/seata/assets/32592585/964a703f-845a-415e-b94f-fde0e46acf72">

- [ ] drawing features like grid snapping, edge routing, etc.

- [ ] property editing

  <img width="218" alt="image" src="https://github.com/seata/seata/assets/32592585/4e7b8e62-7629-4417-994f-3a6ee960b950">

- [ ] diagram artifacts (i.e., import & export diagram)

  This feature is one of the most important ones. The artifacts should be as backward-compatible as possible.

## Features TODO

- [ ] property panel
  Currently, we enable users edit property by directly writing JSON. However, it is a temporary solution for property editing. A more appropriate way should be property panel instead.

  
  <img width="306" alt="image" src="https://github.com/seata/seata/assets/32592585/ce678cd1-5091-457e-b6df-d7df36866dc9">


- [ ] auto layout

  We do not support importing diagram from raw JSON written by users. The diagram json should include extra position information. We can develop auto layout mechanism to enable users to import raw JSON in the designer.

- [ ] validation

  We can do validation before exporting diagram so to avoid parsing errors in the first place.

- [ ] simulation

  We can do simulation of the state machine like [bpmn token simulation](https://github.com/bpmn-io/bpmn-js-token-simulation).

- [ ] one-click hot deployment

  We can develop hot deployment of Saga state machine mechanisms in the backend, and use a "deploy" button for one-click deployment.