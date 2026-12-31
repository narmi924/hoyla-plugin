# Hoyla 榴庭的 Claude 和 Codex 插件

[English](README.md)

[Hoyla](https://hoyla.homes) 把户型图变成带真实尺寸、能走进去的 3D 的家。装上这个插件，Claude 或 Codex 可以直接在里面修改：换风格、只刷一面墙、定制图库里没有的家具、调灯光，并检查尺寸是否放得下。每一处改动约一秒内显示在你打开的 Hoyla 页面上，都可以还原。

使用你已有的 Claude 或 ChatGPT 订阅，不需要 API 密钥。

## 安装

Claude Code：

```
/plugin marketplace add narmi924/hoyla-plugin
/plugin install hoyla@hoyla
```

然后运行 `/mcp`，选择 hoyla，点 Authenticate。

Codex：

```
codex plugin marketplace add narmi924/hoyla-plugin
codex plugin add hoyla@hoyla
codex mcp login hoyla
```

浏览器会打开 Hoyla。登录或注册后选择“允许”。

Claude 桌面版或 claude.ai：打开 [Claude 目录里的 Hoyla](https://claude.ai/directory/hoyla)，添加即可。

## 示例

Hoyla 里还没有家时，描述一下你的家，agent 会先搭建一套。需要准确的模型，请到 [hoyla.homes](https://hoyla.homes) 上传户型图：房源截图、楼书的一页或图纸的照片。

- 我家约 70 平方米，两室一厅。先搭出来，风格安静、温暖。
- 把客厅做成侘寂风，沙发背后的墙刷深绿。
- 给客厅三种差别明显的方向，并排比较。
- 加一架立式钢琴，带琴凳。
- 我父母要来长住，看看需要调整什么，直接改。
- 客厅晚上太暗，调整灯光，给我看晚上八点的效果。

## 功能

|      |                                                                  |
| ---- | ---------------------------------------------------------------- |
| 开始 | 从户型图、几句描述或现成的样板得到一套家                         |
| 风格 | 112 套来自真实项目的风格，整屋或单间，同一机位并排比较           |
| 材料 | 地面、墙面、顶面、门、柜门、布料、台面，任意颜色；可以只刷一面墙 |
| 家具 | 添加、移动、改尺寸、按人数配椅子；图库里没有的用零件定制         |
| 灯光 | 每盏灯的灯形、色温、亮度；按城市、日期和朝向计算的阳光           |
| 户型 | 打通或砌回一面墙，加门窗，改房间用途。承重墙不能改动             |
| 检查 | 重叠、通道、书桌和餐桌的照度、日照时长、地板和墙漆的工程量       |

几处改动可以合并为一步，一次还原。

## 你的数据

agent 可以读取和修改你 Hoyla 账号里的家。它不能查看密码和付款信息，不能删除整套家，也不能邀请别人。你可以随时在 Hoyla 里断开。见[隐私说明](https://hoyla.homes/privacy)和[帮助](https://hoyla.homes/help)。
