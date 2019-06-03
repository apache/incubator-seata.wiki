# Multi-configuration Isolation

Seata supports Multi-configuration Isolation since 0.6.1,You can configure it in the following steps.

## use case 

Suppose we now have a test environment in which we want to read only the configuration items corresponding to the test environment.

### 1.Environment Configuration 

Seata provides two ways to set up different environments:
- **-Denv=test**,where test is the name of the environment.
- Use **SEATA_CONFIG_ENV** as the key of environment variable,and it's value will be the name of the environment.[**recommended**]