# NVS Provisioning 设计

## 目的

本功能为 [imcp.pro](https://imcp.pro) 平台定制。产测时，SN 和 Device Key 由外部工具直接写入 NVS，不再烧录 eFuse。固件需要能够从 NVS 读取这两个值来完成激活，因此增加一个编译开关，按需启用该能力。

## 配置

在 `main/Kconfig.projbuild` 新增编译选项：

```
CONFIG_XIAOZHI_PROVISION_NVS
```

* **开启**：固件允许使用 NVS 中的 SN 和 Device Key。
* **关闭（默认）**：沿用原有的 eFuse 路径。

## 行为

开启 `CONFIG_XIAOZHI_PROVISION_NVS` 后，`Ota` 在初始化时读取 NVS `provision` 命名空间的 `sn` 和 `key`：

* 两者都存在，且 `key` 是合法的 64 位十六进制字符串：使用 NVS 中的 SN 和 Key 完成激活，Key 通过软件 HMAC-SHA256 参与签名。
* 缺少任意一项，或 `key` 非法：打印警告，回退到 eFuse 路径。
* 未开启该配置：不读取 NVS，直接走 eFuse 路径。
