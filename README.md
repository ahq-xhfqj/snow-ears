# snow-ears

白发兽耳小角色的矢量头像与图标资源,主要用作 FlClash / Mihomo 的策略组图标。

<p align="center">
  <img src="snow-ears.png" width="256" alt="snow-ears">
</p>

## 文件

| 文件 | 说明 |
| --- | --- |
| `snow-ears.svg` | 矢量源文件,透明背景,画布 1600 × 1600 |
| `snow-ears.png` | 1024 × 1024 透明背景预览图,给不支持 SVG 的场景使用 |

## 在 FlClash 中使用

在 **进阶配置 → 脚本** 里新建覆写脚本,把图标链接填进去:

```js
function main(config) {
  const ICON = "https://raw.githubusercontent.com/<用户名>/snow-ears/main/snow-ears.svg";
  const groups = config["proxy-groups"] || [];
  for (const g of groups) {
    if (!g.icon) g.icon = ICON;   // 只给没有图标的分组设置
  }
  return config;
}
```

把 `<用户名>` 换成你的 GitHub 用户名。

### 链接加载不出来时

直链托管在 GitHub 上,国内网络可能需要代理。可以换成下面的镜像写法:

```text
# jsDelivr(有缓存延迟)
https://cdn.jsdelivr.net/gh/<用户名>/snow-ears@main/snow-ears.svg

# gh-proxy 前缀
https://gh-proxy.com/https://raw.githubusercontent.com/<用户名>/snow-ears/main/snow-ears.svg
```

如果客户端不显示 SVG,把链接末尾的 `snow-ears.svg` 换成 `snow-ears.png` 即可。

## 作为图标集订阅(可选)

在仓库根目录再放一个 `icons.json`,就能把这个仓库当作 JSON 图标集,添加到 FlClash 的图标集里:

```json
{
  "name": "snow-ears",
  "icons": [
    {
      "name": "snow-ears",
      "url": "https://raw.githubusercontent.com/<用户名>/snow-ears/main/snow-ears.svg"
    }
  ]
}
```

订阅链接:

```text
https://raw.githubusercontent.com/<用户名>/snow-ears/main/icons.json
```

## 制作说明

`snow-ears.svg` 由原始位图抠除外围白底后,按 9 个灰度层描边生成,保留了围巾、衣服的灰色层次和腮红。头发与耳朵的白色是图形本身的一部分,不是透明区域。

## 声明

- 原图作者 / 来源:**待补充**
- 矢量化只是格式转换,不改变原作品的权利归属。
- 仅供个人使用,不用于商业用途。
