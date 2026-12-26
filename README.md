# MuteSee 加密网关配置

本仓库只存放 MuteSee 内置音源网关的**加密配置 JSON**，供 MuteSee App 在运行时导入，恢复酷我 / 酷狗 / 网易云 / QQ / 汽水 / 咪咕等内置平台的搜索与解析能力。以后网关地址或密钥变化时，只需更新这里的 JSON，**无需重新安装 APK**。

## 文件

| 文件 | 说明 |
|---|---|
| `mutesee-gateway-config.json` | 加密配置信封（AES-256-GCM，`kind=mutesee_gateway_enc`），可直接导入 MuteSee |

## 怎么用

1. 下载 [`mutesee-gateway-config.json`](mutesee-gateway-config.json)（点右上角 Raw 或下载按钮）。
2. 打开 MuteSee → **设置 → 音源 → 内置音源网关 → 导入配置**。
3. 粘贴 JSON 内容，或点「选择 JSON 文件」选中下载的文件，再点「校验并导入」。
4. 弹窗显示「网关已配置」即可使用内置平台；以后配置更新时重复以上步骤即可整份覆盖。

## 说明

- 文件是加密信封，明文不落盘；导入成功立即生效并清空缓存，失败会保留旧配置。
- 配置内容包含网关镜像地址、签名密钥、应用标识、QQ/汽水搜索代理以及咪咕签名盐与设备 ID。
- 本仓库不包含明文配置、签名密钥或 APK 源码；MuteSee 源码见 [MTK6891/MuteSee](https://github.com/MTK6891/MuteSee)。
- 加密只是提高门槛，不能防止有经验的逆向者从客户端提取密钥；请勿将本配置用于未经授权的用途。
