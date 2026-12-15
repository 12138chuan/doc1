# 胃安 · 医生工作台（医生端）

纯静态页面，**可以直接部署到 GitHub Pages**。医生端页面自己充当候诊台：患者端通过 MQTT-over-WebSocket 公共信令把它连起来，订单、接诊、诊室号和视频信令都在两个浏览器之间完成，视频画面是 WebRTC 点对点。

## GitHub Pages 部署

1. 把本文件夹里的**全部内容**上传到一个仓库（例如 `12138chuan/doc`），开启 GitHub Pages。
2. 患者端再把用户端文件夹上传到另一个仓库（例如 `12138chuan/user`）。
3. 两个文件夹里的 `js/clinic.js` 都要保留同一个 `deskId`（默认 `wsv-desk-weian-2026`）。
4. 两个页面都用 **https** 打开；医生端在电脑上打开患者端地址，患者用手机打开患者端地址。
5. **不需要后端、不需要启动任何 bat、不需要 Codespaces。** 只要两端浏览器都能联网访问 MQTT 信令服务器（默认 broker.emqx.io）即可。

医生端「我的 → 手机 / 平板接入」里会显示患者端地址。GitHub Pages 下患者端默认是 `https://<用户名>.github.io/user/`；如果仓库名不是 `user`，在 `js/clinic.js` 里填写 `patientUrl`。

## 本机静态预览

在医生端文件夹里运行：

```powershell
python -m http.server 8000
```

然后打开 `http://localhost:8000/`。患者端也起一个静态服务，打开它自己的地址；两端都保持联网。

## 如果以后想改回自建问诊服务

`js/clinic.js` 默认：

```js
window.WA_CLINIC = {
  mode: 'peer',
  deskId: 'wsv-desk-weian-2026',
  base: '',
  patientUrl: ''
};
```

把 `mode` 改成 `server` 并把 `base` 填上 Node / Python 问诊服务地址，或直接在网址后加 `?api=https://...`，就会切回原来的 WebSocket 问诊服务模式。

## 注意

- 纯静态版依赖 MQTT-over-WebSocket 公共信令，需要互联网；同 WiFi 但不联网时打不了视频。
- 订单存在**医生端浏览器本机存储**里，所以换电脑、清浏览器数据后订单不跟着走。要跨设备持久保存，用 `mode: 'server'`。
- 正式上线仍需要医生账号、正式证书、真实支付回调与互联网诊疗资质。
