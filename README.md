# elinkeos

[打开 ELINK miniOS 4.3.3 测试控制台](https://jasonydg.github.io/elinkeos/)

这是独立的测试站。控制台可离线使用。本次 OTA 仅适用于 **ZKC21S TV 版，DA14585 五触点，2.13 英寸黑白红 250 × 122，Flash 标识 A112**。不适用于标准版 21S、21V、21B、GR、OM 或其他机型。

## 测试升级

支持从 3.0.8、3.0.9、4.3.0、4.3.1 和 4.3.2 的受支持 TV 固件升级。已完成控制台与固件仿真测试，实屏效果仍待验证。

1. 保留重要图片和自定义文字的副本。用 Windows Chrome 或 Edge 打开控制台，在首页连接目标屏幕，核对型号、版本、蓝牙尾号和电池电压。请先断开其他连接同一屏幕的控制台。
2. 打开「系统维护 → 固件升级」。电压至少为 2.85 V，输入大写 `UPDATE` 并按提示操作。已激活的设备需核对屏幕上的六位升级码。
3. 保持供电、连接和页面开启，等待重启、回读版本和 TV 授权状态。若结果未确认，先重新连接核对，避免重复写入。
4. 在「应用管理」中预览每日英语、每日金句和自制日签。旧内容在升级后保留原字迹。换用新排版时请核对原文后更新。若希望删除旧版日历计划，可手动暂停和卸载。

## 本次文件

- [单文件控制台](https://github.com/JasonYDG/elinkeos/raw/refs/heads/main/index.html) 已内置本次 OTA，可保存为 HTML 后离线使用。
- [21S TV 4.3.3 独立 OTA](https://github.com/JasonYDG/elinkeos/raw/refs/heads/main/ZKC21S-DA14585-TV-4.3.3.ota.json) 与内置包一致，只需升级一次。

| 项目 | 标识或 SHA-256 |
| --- | --- |
| 固件 ID | `de516c5b` |
| OTA 文件 | `362765a933f46a7bf6f5f22b7751664a880ff46cc8317c802e472621fddb1a61` |
| 固件应用 | `6e13f0dc179dd92f3b64c12581df43b680ce922ee581173fc772519200ea807b` |
| 控制台 | `ec0a8a78213fa72e49d33cde620cf25c194afbbfa74f19d73bda3e42ef6bdb4f` |
