# Syscall
|               | 占坑者 | 完成情况 |
| ------------- | ------------- | ------------- |
| `sys_iommu_create`  | heheda  | 完成 |
|  `sys_bti_create` | heheda  | 完成 |
| `sys_bti_pin`| heheda | 完成  |
| `sys_pmt_unpin`| heheda | 完成 |
| `sys_bti_release_quarantine`| heheda | 完成 |
| `sys_interrupt_ack`| heheda | 完成 |
| `sys_interrupt_bind`| heheda | 完成 |
| `sys_interrupt_create`| heheda | 部分完成 |
| `sys_interrupt_destroy`| heheda | 完成 |
| `sys_interrupt_trigger`| heheda | 完成 |
|` sys_interrupt_wait`| heheda | 完成 |
| `sys_vmo_set_cache_policy` | rzswh | 完成，通过部分测试 |
| `sys_vmo_get_cache_policy` | rzswh | 完成 |
| `sys_vmo_create_physical` | rzswh | 完成，通过测试 |
| `sys_vmo_create_child` for SLICE | rzswh | 完成，通过测试 |
| `sys_vmo_create_contiguous` | rzswh | 完成，通过部分测试 |


# kernel object
| | 占坑者 | 完成情况 |
| ------------- | ------------- | -------|
| `IOMMU`  | heheda  | dummy |
|`bti`| heheda| 完成|
|`pmt`|heheda| 完成|

# 其他
heheda: 我准备开始搞interrupt了！