# KPW3通过网络实现KOReader远程翻页（翻页笔+KOReader HTTP调试器）
KOReader开启HTTP调试器后，可以通过在手机或电脑上访问特定网址实现翻页功能，那么用翻页笔控制翻页只需要在手机或电脑上用按键映射软件设置一下，当检测到翻页笔的PgUp或PgDn输入就访问特定网址，从而实现远程翻页功能。
## 购买清单
### 1 .翻页笔（能翻页就行，20块左右）
### 2. Type-C/Micro转USB转接头（如果只用电脑做按键映射，可以不买）
## Kindle前置要求
### 1. 已完成越狱 越狱教程 https://bookfere.com/post/1075.html
### 2. 已安装MRPI、KUAL、Koreader插件 安装教程 https://bookfere.com/post/311.html
## 具体操作教程
### KOReader设置部分
KOReader点击上方菜单，点击扳手（第4个），更多工具-KOReader HTTP调试器，设置端口，这里以10056为例。建议开启“自动启动HTTP服务器”，接着开启HTTP服务器即可。
### 按键映射部分
### 1. 手机（安卓）
将翻页笔接收器通过转接头插到手机上。下载任意按键映射软件，这里以 [Key Mapper](https://apkpure.com/key-mapper-floating-buttons/io.github.sds100.keymapper) 为例，其它软件也是同样的思路。打开软件后按提示给予相应权限。  
点击右下角+号创建新映射，点击录制触发器，按下翻页笔的上键，检测到Page Up输入即可。接着点击动作，添加操作，选择 应用-HTTP请求，HTTP方法选择GET，描述填入“上一页”，URL填入 http://192.168.1.147:10056/koreader/event/GotoViewRel/-1  
  
**（重要）192.168.1.147:10056 要改成你的kindle的ip地址和端口，kindle的ip地址可以在 KOReader-上方菜单齿轮（第3个）-网络-网络信息 查看。**  
**（重要）建议登录你家路由器后台为kindle分配固定的静态ip，防止ip动态分配导致按键映射失效。** 一般在路由器后台-局域网设置-DHCP静态IP分配 可以设置，给kindle的mac地址绑定任意一个静态ip即可。

填写完URL后即可点击完成，“条件”和“选项”栏不用设置。  
“下一页”的按键映射也是同样的步骤，把URL改成 http://kindleip:8080/koreader/event/GotoViewRel/1 即可。  
按键映射设置完后，软件主页显示“已启用”即可，可以自行测试翻页效果。

### 2.电脑（Windows）
这里以 [AutoHotkey v2.0](https://www.autohotkey.com/) 为例。安装好后点击 win键-最近添加 打开 AutoHotkey Dash，点击New script创建新脚本，重命名并保存后找到新脚本文件，用记事本打开，映射脚本可以参考下面。

**（重要）192.168.1.147:10056 要改成你的kindle的ip地址和端口，kindle的ip地址可以在 KOReader-上方菜单齿轮（第3个）-网络-网络信息 查看。**  
**（重要）建议登录你家路由器后台为kindle分配固定的静态ip，防止ip动态分配导致按键映射失效。** 一般在路由器后台-局域网设置-DHCP静态IP分配 可以设置，给kindle的mac地址绑定任意一个静态ip即可。

    ; ===== HTTP 请求 =====
    HttpGet(url) {
      whr := ComObject("WinHttp.WinHttpRequest.5.1")
      whr.Open("GET", url, false)
      whr.Send()
    }

    ; ===== 下一页 =====
    PgDn:: {
      HttpGet("http://192.168.1.147:10056/koreader/event/GotoViewRel/1")
    }
    ; ===== 上一页 =====
    PgUp:: {
      HttpGet("http://192.168.1.147:10056/koreader/event/GotoViewRel/-1")
    }
修改好后保存即可，双击脚本文件，任务栏右侧显示脚本在运行即可，可以自行测试翻页效果。
