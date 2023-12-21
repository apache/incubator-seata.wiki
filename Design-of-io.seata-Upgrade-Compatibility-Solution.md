# Background
   The package name for Seata is planned to be changed to org.apache.seata in the future. After changing the name, it is important to ensure that existing users of io.seata can upgrade smoothly.


# Target
   Users will not need to make any additional code, configuration, or dependency changes; simply upgrading the POM dependency to a higher version will be compatible with the user's usage.

![image](https://github.com/apache/incubator-seata/assets/8758457/a7d1d6dc-e0f0-476b-ae5c-b5f5cbfc37ed)


# Architecture design
  
![image](https://github.com/apache/incubator-seata/assets/8758457/4ada4f55-ca9c-485a-b39a-0be49426d5ea)


# Detail design
  ### API
  ### @annotation
  ### SPI（inner SPI、public SPI）
