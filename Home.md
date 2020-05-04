# Syscall
|               | 占坑者 | 完成情况 |
| ------------- | ------------- | ------------- |
| `sys_iommu_create`  | heheda  | 完成 |
|  `sys_bti_create` | heheda  | 完成 |
|`sys_bti_pin`| heheda | 完成  |
|`sys_pmt_unpin`| heheda | 完成 |
|`sys_bti_release_quarantine`| heheda | 完成 |
| `sys_vmo_set_cache_policy` | rzswh | 部分完成，与未实现调用相关细节没有实现，暂时无法测试 |
| `sys_vmo_get_cache_policy` | rzswh | 完成 |
| `sys_vmo_create_physical` | rzswh | 完成，暂未测试 |
| `sys_vmo_create_child` for SLICE | rzswh | 完成，通过测试 |
| `sys_vmo_create_contiguous` | rzswh | 写完了框架，等待pin的实现 |


# kernel object
| | 占坑者 | 完成情况 |
| ------------- | ------------- | -------|
| `IOMMU`  | heheda  | dummy |
|`bti`| heheda| 完成|
|`pmt`|heheda| 完成|

# 其他
heheda: 我开始写 pinned page 相关的东西了-写完了，但是没做pin之后其他操作的检查

heheda：占坑 ZX_INFO_PROCESS_VMOS