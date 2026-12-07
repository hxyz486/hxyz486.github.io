来来回回写了好久，写一会鸽一会
# 一、手机计算机取证（第51–84题）
## 51. 导致计算机自动关机的自启服务实际执行哪个脚本？（答案格式：以 / 开头的 Linux 绝对路径，保留原始大小写和前导点）
仿真发现过一段时间会自动关机，全局搜索一下关机指令，发现结果一大堆
连续开了几次虚拟机，不难发现是固定时间自动关机，脚本大小应该是很小的，所以对大小进行筛选

| 指令                  | 作用                         | 示例                        |
| ------------------- | -------------------------- | ------------------------- |
| `shutdown`          | 系统关机/重启（最推荐）               | `sudo shutdown -h now`    |
| `poweroff` / `halt` | 直接关机                       | `sudo poweroff`           |
| `reboot`            | 直接重启                       | `sudo reboot`             |
| `systemctl`         | systemd 服务管理器（Deepin 默认使用） | `sudo systemctl poweroff` |
![](../assets/posts/2026-shuzheng-cup-preliminary/6ae9bdb47d2a-file-20261205160832493.png)
很明显就是这个了，200s自动关机，值得注意的是
在 OSTree 的设计中，为了保证 `/var` 目录在系统升级时能被保留，通常会规定 `/usr/local` 实际上指向 `/var/usrlocal`
![](../assets/posts/2026-shuzheng-cup-preliminary/3ed066081b09-file-20261205160832491.png)
有一说一，给ai直接就秒了，手搓还挺费劲，也许有更简单的办法？
/usr/local/bin/.sysupd
## 52. 伪装成系统更新的自启服务，其单元文件中 After 的原值是什么？（答案格式：按原样填写，英文字母小写，使用英文句点）
就上一题的答案就行检索，sysupdate.service
![](../assets/posts/2026-shuzheng-cup-preliminary/8db6012d66e3-file-20261205160832490.png)
default.target
## 53. Deepin 的 AI 助手“小 U 同学”保存的服务提供商标识是什么？（答案格式：小写英文字母，只填标识）
知道了是什么文件之后我们直接把服务禁用就可以正常使用了
```
sudo systemctl disable --now sysupdate.service
```
打开设置可以看到是kimi（真有钱），也就是moonshot
![](../assets/posts/2026-shuzheng-cup-preliminary/ad355775be66-file-20261205160832488.png)
以防万一我们再翻一下数据库（都官方在线模型了也没有什么必要）
![](../assets/posts/2026-shuzheng-cup-preliminary/83927d6df84b-file-20261205160832487.png)
moonshot
## 54. 找出解锁苹果备份的口令。（答案格式：8 位半角数字，按 YYYYMMDD 填写）
看答案格式，明显就是年月日组合的8位数字，那就是之类的了
我们打开日历看看
![](../assets/posts/2026-shuzheng-cup-preliminary/d7ee1f27ca71-file-20261205160832485.png)
20200725是女儿生日，试一下密码
![](../assets/posts/2026-shuzheng-cup-preliminary/cb868788aee0-file-20261205160832482.png)
20200725
## 55. 维克日记中，嫌疑人在哪一天记下用 BleachBit 清理浏览器记录？（答案格式：YYYY-MM-DD）
实在是找不到日记的解密密码，直接看软件的数据库吧，先找到软件的名称
![](../assets/posts/2026-shuzheng-cup-preliminary/2244db2628ba-file-20261205160832484.png)
搜索vic-diary，找到了diary.mdb，打开发现内容以base64的方式保存明文保存，统一为eyJ开头
![](../assets/posts/2026-shuzheng-cup-preliminary/ba5428d71d1f-file-20261205160832479.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/09b2aa2f81c5-file-20261205160832477.png)
编写脚本提取这些字符并转换
```
"""

extract_base64_json.py —— 从二进制检材中提取 Base64 编码的 JSON 数据

适用场景：日记/笔记类应用的私有存储文件（如 diary.mdb），正文以

Base64(JSON) 形式嵌入在二进制中。特征：JSON 以 {" 开头，Base64

编码后固定以 eyJ 开头。

用法：

    python extract_base64_json.py <输入文件> [-o 输出文件] [--json 输出.json]

示例：

    python extract_base64_json.py diary.mdb

    python extract_base64_json.py diary.mdb -o 结果.txt --json 结构化.json

依赖：仅 Python 标准库（3.8+）

"""

import argparse

import base64

import binascii

import datetime

import json

import re

import sys

# 连续 Base64 字符的最小长度，低于此长度的视为噪声

MIN_LEN = 50

# 需要筛选的前缀：eyJ 解码后即 {"（JSON 对象开头）

PREFIXES = (b"eyJ",)

# 解码后必须包含的键，用于确认是目标数据（可按需修改，留空则不过滤）

REQUIRED_KEYS = ("docType",)

def find_base64_blobs(data: bytes) -> set:

    """从二进制数据中捞出所有疑似 Base64 长串"""

    return set(re.findall(rb"[A-Za-z0-9+/]{%d,}={0,2}" % MIN_LEN, data))

def try_decode_json(blob: bytes):

    """尝试把一段 Base64 解码并解析为 JSON，失败返回 None"""

    # Base64 长度应为 4 的倍数，不足则补齐

    pad = b"=" * (-len(blob) % 4)

    try:

        raw = base64.b64decode(blob + pad)

        obj = json.loads(raw)

    except (binascii.Error, UnicodeDecodeError, json.JSONDecodeError):

        return None

    return obj if isinstance(obj, dict) else None

def extract(data: bytes):

    """提取全部符合条件的记录：[(排序键, base64串, json对象), ...]"""

    results, seen = [], set()

    for blob in find_base64_blobs(data):

        if not blob.startswith(PREFIXES):

            continue

        obj = try_decode_json(blob)

        if obj is None:

            continue

        if REQUIRED_KEYS and not all(k in obj for k in REQUIRED_KEYS):

            continue

        key = obj.get("id") or str(blob[:32])

        if key in seen:          # 去重

            continue

        seen.add(key)

        sort_key = obj.get("createdTime") or obj.get("updatedTime") or 0

        results.append((sort_key, blob.decode(), obj))

    results.sort(key=lambda x: x[0])

    return results

def fmt_ts(ms):

    """毫秒时间戳 -> 可读时间"""

    try:

        return datetime.datetime.fromtimestamp(ms / 1000).strftime("%Y-%m-%d %H:%M:%S")

    except (TypeError, ValueError, OSError):

        return "-"

def render_plain(results) -> str:

    """渲染成人读的文本报告"""

    lines = [f"共提取 {len(results)} 条记录", ""]

    for _, _, obj in results:

        title = obj.get("title", "(无标题)")

        created = fmt_ts(obj.get("createdTime"))

        updated = fmt_ts(obj.get("updatedTime"))

        lines.append(f"===== {title} =====")

        lines.append(f"[创建: {created} | 修改: {updated} | id: {obj.get('id', '-')}]")

        lines.append(str(obj.get("content", "")).strip())

        lines.append("")

    return "\n".join(lines)

def render_md(results, source) -> str:

    """渲染成 Markdown 报告（提取 -> 解码 -> 转换为文档）"""

    out = [f"# 检材解析报告：{source}", "",

           f"> 提取时间：{datetime.datetime.now().strftime('%Y-%m-%d %H:%M')}  ",

           f"> 共提取 **{len(results)}** 条记录（Base64 → JSON → Markdown）", "",

           "| # | 标题 | 创建时间 | 修改时间 |", "|---|------|----------|----------|"]

    for i, (_, _, obj) in enumerate(results, 1):

        title = str(obj.get("title", "(无标题)")).replace("|", "\\|")

        out.append(f"| {i} | {title} | {fmt_ts(obj.get('createdTime'))} | {fmt_ts(obj.get('updatedTime'))} |")

    out.append("\n---\n")

    for i, (_, _, obj) in enumerate(results, 1):

        out.append(f"## {i}. {obj.get('title', '(无标题)')}")

        out.append(f"**创建**：{fmt_ts(obj.get('createdTime'))}　**修改**：{fmt_ts(obj.get('updatedTime'))}　**ID**：`{obj.get('id', '-')}`\n")

        content = str(obj.get("content", "")).strip().replace("\r\n", "\n")

        out.append(content)

        # 附：content 之外的附加字段（如内嵌的 PGP/base64 片段提示）

        extra = {k: v for k, v in obj.items()

                 if k not in ("title", "content", "json", "createdTime", "updatedTime", "id", "docType")}

        if extra:

            out.append("\n<details><summary>其他字段</summary>\n")

            out.append("```json\n" + json.dumps(extra, ensure_ascii=False, indent=2) + "\n```")

            out.append("\n</details>")

        out.append("\n---\n")

    return "\n".join(out)

def main():

    ap = argparse.ArgumentParser(description="从二进制检材中提取 Base64 编码的 JSON 数据")

    ap.add_argument("input", help="输入文件路径")

    ap.add_argument("-o", "--output", help="文本报告输出路径（默认打印到屏幕）")

    ap.add_argument("--json", dest="json_out", help="结构化 JSON 输出路径")

    ap.add_argument("--md", dest="md_out", help="Markdown 报告输出路径（转换结果）")

    ap.add_argument("--keys", help="仅输出指定字段，逗号分隔，如: title,content")

    args = ap.parse_args()

    try:

        data = open(args.input, "rb").read()

    except OSError as e:

        sys.exit(f"[!] 无法读取输入文件: {e}")

    results = extract(data)

    if not results:

        sys.exit("[!] 未提取到任何记录（可尝试调小 MIN_LEN 或修改 REQUIRED_KEYS）")

    print(f"[+] 提取到 {len(results)} 条记录")

    if args.json_out:

        dump = []

        for _, b64, obj in results:

            item = {k: obj[k] for k in args.keys.split(",")} if args.keys else obj

            item["_base64"] = b64

            dump.append(item)

        with open(args.json_out, "w", encoding="utf-8") as f:

            json.dump(dump, f, ensure_ascii=False, indent=2)

        print(f"[+] 结构化 JSON 已写入 {args.json_out}")

    report = render_plain(results)

    if args.output:

        with open(args.output, "w", encoding="utf-8") as f:

            f.write(report)

        print(f"[+] 文本报告已写入 {args.output}")

    else:

        print(report)

    if args.md_out:

        with open(args.md_out, "w", encoding="utf-8") as f:

            f.write(render_md(results, args.input))

        print(f"[+] Markdown 报告已写入 {args.md_out}")

if __name__ == "__main__":

    main()
```
![](../assets/posts/2026-shuzheng-cup-preliminary/2e7770725c7c-file-20261205160832476.png)
2026-06-15
## 56. 结合电脑日记和 U 盘聊天记录，对方投标报价比公司确认的底价高多少万元？（答案格式：非负整数，如100）
根据日记可以判断公司底价为960万，同时日记提示u盘截图
发现u盘有BitLocker的加密，用54题的口令解密ios备份查看发现有一个密码管家的app
![](../assets/posts/2026-shuzheng-cup-preliminary/d4493d3c479b-file-20261205160832471.png)
找到密码：MyUpan@1111
## 57. 恢复维克日记中异常邮件隐藏的信息。用其中哪个口令能解锁 VeraCrypt 外层卷？（答案格式：只填口令，保留原始大小写和符号，不加引号）
先前日记解码之后有一个异常记录
![](../assets/posts/2026-shuzheng-cup-preliminary/fbcfb95b012e-file-20261205160832474.png)
base64解码得到密码，但是是错的。。。
`nowayisway308`
![](../assets/posts/2026-shuzheng-cup-preliminary/a5482a413fb5-file-20261205160832473.png)
我们在桌面上探索一下，发现了一个40mb的xlsx还不能打开，推测是容器
还有一个html文件，发现是邮件解码，但是电脑上把没有邮件软件，发现4月23日的日记为邮件风格的排版，成功解码得到密码
![](../assets/posts/2026-shuzheng-cup-preliminary/1bde93452a48-file-20261205160832469.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/421caedff372-file-20261205160832468.png)
`workhard@1010`
## 58. 根据加密卷中的家长会通知和电脑日历，孩子在开会当天已满多少周岁？（答案格式：整数，如100）
vc容器中有一个家长会通知书，结合第54题得到的生日2020-07-25，得到答案为6
![385](../assets/posts/2026-shuzheng-cup-preliminary/f104ee9b6834-file-20261205160832467.png)
6
## 59. 结合外层卷里的档案和家庭线索，找出 VeraCrypt 隐藏卷的解锁口令。（答案格式：只填口令，保留原始大小写和符号，不加引号）
vc容器有个压缩包需要密码
![](../assets/posts/2026-shuzheng-cup-preliminary/d8af99caac18-file-20261205160832464.png)
结合上题的信息知道小名为吨吨，密码则是dundun@20200725
![](../assets/posts/2026-shuzheng-cup-preliminary/3484b777ae77-file-20261205160832465.png)
成功解密
![](../assets/posts/2026-shuzheng-cup-preliminary/675cd2b20d45-file-20261205160832462.png)
weiledundun@1116
## 60. 苹果备份中保存的 U 盘 BitLocker 密码是什么？（答案格式：只填密码，保留原始大小写和符号，不加引号）
先定位到可疑软件，一下子就找到了。。。
![](../assets/posts/2026-shuzheng-cup-preliminary/40a142192d5c-file-20261205160832461.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/231e6fab421c-file-20261205160832459.png)
解密成功
![](../assets/posts/2026-shuzheng-cup-preliminary/4770d687466b-file-20261205160832455.png)
MyUpan@1111
## 61. U 盘中，发送网盘链接的聊天时间，与截图中文件的分享时间相差多少分钟？（答案格式：半整数，如100）
相减得到答案，2
![](../assets/posts/2026-shuzheng-cup-preliminary/ebaa3f470def-file-20261205160832452.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/7c068851f0e3-file-20261205160832450.png)
2
## 62. 结合 U 盘转账凭证和电脑账本，找出智慧城市二期定金的交易流水号。（答案格式：20 位半角数字，保留前导零）
先找到定金，5w，与截图对应上
![](../assets/posts/2026-shuzheng-cup-preliminary/a328d2b6b483-file-20261205160832447.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/129206f8def2-file-20261205160832395.png)
20260517205107886542
## 63. 恢复 U 盘中被删除的智慧城市三期技术方案。恢复文件的 SHA-256 是什么？（答案格式：64 位十六进制字符，字母大写，不加 0x 或空格）
其实根本恢复不出来。。。只有一个损坏文件
![](../assets/posts/2026-shuzheng-cup-preliminary/3a645ba83452-file-20261205160832445.png)
29504AFF5FAA7A5CC3A0AC8C628F222BB92B2281395BE8363A0690BCB5E6E7BB
## 64. 苹果备份中配置的 iCloud 账户邮箱是什么？（答案格式：完整邮箱地址，英文字母小写）
直接嗦
![](../assets/posts/2026-shuzheng-cup-preliminary/748afdc7a713-file-20261205160832444.png)
maryxielee@icloud.com
## 65. 苹果备份对应手机的设备序列号是什么？（答案格式：10 位大写英文字母或半角数字，不加空格）
送分了
![](../assets/posts/2026-shuzheng-cup-preliminary/3208d78d9757-file-20261205160832442.png)
LCJQX2M41L
## 66. 苹果照片 IMG_0017.JPG 在照片库中记录的纬度是多少？（答案格式：保留小数点后六位，如12.123456）
在photo.sqlite搜一下就找到了
![](../assets/posts/2026-shuzheng-cup-preliminary/1b00b0ce539f-file-20261205160832441.png)
39.894584
## 67. 嫌疑人向豆包咨询微信删除的聊天记录能否恢复，这条提问所属的会话 ID 是什么？（答案格式：数字，如00123456789）
![](../assets/posts/2026-shuzheng-cup-preliminary/61c3d875f359-file-20261205160832434.png)
38445612129797122
## 68. 苹果备份记录的 WPS Office 内部构建号是什么？（答案格式：A.B.C 形式，如a.b.c）
选中iTunesMetadata部分，进行base64转换![](../assets/posts/2026-shuzheng-cup-preliminary/59354f76fe01-file-20261205160832439.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/79e6acd5a66b-file-20261205160832437.png)
26.10.0232860
## 69. 计算机浏览器访问 iPhone 文件闪传入口时，使用的端口是多少？（答案格式：纯数字，如8080）
![](../assets/posts/2026-shuzheng-cup-preliminary/63922c620242-file-20261205160832436.png)
2333
## 70. 电脑通过 iPhone 文件闪传下载的照片，其在 iPhone 备份中的 JPEG 原件的 SHA-256 是什么？（答案格式：64 位十六进制字符，字母大写，不加 0x 或空格）
打开url，解码
![](../assets/posts/2026-shuzheng-cup-preliminary/71a18facb9cc-file-20261205160832432.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/8653a304437a-file-20261205160832428.png)
uuid：39D981FC-9C90-4FEE-8E87-467B6AC4FB7A，定位
![](../assets/posts/2026-shuzheng-cup-preliminary/172747859d79-file-20261205160832429.png)
00162C96-C49E-4267-A1F6-4CE99779E9E7.JPG
![](../assets/posts/2026-shuzheng-cup-preliminary/4acccfbacb41-file-20261205160832426.png)
D97AF6F22CF196A5D37D5E4C200B7657ACB9AF67462AA41D969D13527DEE1612
## 71. 华为手机通过文件闪传接收的投标签批材料，传输记录里的目标文件路径是什么？（答案格式：以 / 开头的绝对路径，保留原始大小写和扩展名）
打开电脑上的豆包，发现有很多个密码候选，挨个试发现是
`P9x#rG1t6h`
![](../assets/posts/2026-shuzheng-cup-preliminary/7c6cdd24ac53-file-20261205160832425.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/eb537498101e-file-20261205160832423.png)
/storage/Users/currentUser/Download/com.xiaolifaa.fastfiletransfer/0001.docx
## 72. 电脑上的闪传文档夹带一份投标签批单。签批单里的项目编号是什么？（答案格式：AA00-0000-0000 形式，A 为大写英文字母，数字和连字符用半角）
打开发现
![203](../assets/posts/2026-shuzheng-cup-preliminary/da2d59df45ce-file-20261205160832422.png)
600多k的文件不可能只有这些，解压找到隐藏照片
![](../assets/posts/2026-shuzheng-cup-preliminary/a21335ef0238-file-20261205160832420.png)
HZ02-2026-1147
## 73. 恢复 U 盘中已删除的《聊天记录留档.txt》。原始文档的 SHA-256 是什么？（答案格式：64 位十六进制字符，字母大写，不加 0x 或空格）
![](../assets/posts/2026-shuzheng-cup-preliminary/0ba41ccba514-file-20261205160832418.png)
BCD902C8CB3FCA026C3212C171BB275D225FD7C374BC812F57CF2523B0ABBCF9
## 74. 电脑上的闪传文档里留下了一条收币钱包地址线索。原文记录的地址是什么？（答案格式：区分大小写，不加引号或空格）
![](../assets/posts/2026-shuzheng-cup-preliminary/5f06ee790184-file-20261205160832417.png)
TQ7mHx8vJ2kLpR4nYcWbA9dFgS5tUvZ3eK
## 75. 华为微信分身里，嫌疑人在确认收到十万元前指定的收款银行卡尾号是什么？（答案格式：纯数字，如1234）
![](../assets/posts/2026-shuzheng-cup-preliminary/f66cf7e1aabc-file-20261205160832414.png)
3345
## 76. 苹果微信聊天中，嫌疑人请妻子订票前往哪个城市？（答案格式：只填中文城市名，不加国家名称或“市”字）
![](../assets/posts/2026-shuzheng-cup-preliminary/a65553406328-file-20261205160832415.png)
曼谷
## 77. 苹果微信联系人记录中，手机号 13815935789 对应的原始账号标识是什么？（答案格式：按原始值填写，区分大小写，如admin）
![](../assets/posts/2026-shuzheng-cup-preliminary/5473d2a78361-file-20261205160832412.png)
mengfanming2011
## 78. 截至 2026 年 5 月 31 日，隐藏卷账本中已收或已结清的资金共折合多少人民币元？与 U 盘凭证重复的到账只计一次。（答案格式：纯数字整数，如1000000，不加单位或千位分隔符）
12w+10w+22w+12w+5w+(3w+2w)* 6.5=93.5w
![](../assets/posts/2026-shuzheng-cup-preliminary/38be214b81e1-file-20261205160832409.png)
935000
## 79. 从 VeraCrypt 隐藏卷的回收站恢复《境外人员留档.zip》。恢复文件的 SHA-256 是什么？（答案格式：字母大写，不加 0x 或空格）
因为是要恢复的文件，我们使用x-ways看一下
![](../assets/posts/2026-shuzheng-cup-preliminary/7956203adb74-file-20261205160832407.png)
定位到是这个文件
![](../assets/posts/2026-shuzheng-cup-preliminary/33e25e429531-file-20261205160832406.png)
43B8517B4C138B13C398B5C7FF4B76E9D8B6924D3DF8B1A5220A745682681ADB
## 80. 综合聊天、转账与隐藏卷账本，智慧城市二期约定款项尚欠多少万元？（答案格式：整数，如1000000，不加单位或千位分隔符）
总计50w欠款
![](../assets/posts/2026-shuzheng-cup-preliminary/9ca56dcca75a-file-20261205160832400.png)
银行转账5w
![](../assets/posts/2026-shuzheng-cup-preliminary/f49cf0df4c1b-file-20261205160832404.png)
微信又是10w，相减得到答案
![](../assets/posts/2026-shuzheng-cup-preliminary/a482b655539f-file-20261205160832403.png)
35w
## 81. 结合家长会通知和日历，找出外层卷中现存加密 RAR 的解包口令。（答案格式：只填口令，保留原始大小写和半角符号，不加引号）
见59题
dundun@20200725
## 82. 解锁 U 盘加密分区后，文件系统中的卷序列号是什么？（答案格式：16 位十六进制字符，字母大写，保留前导零，不加 0x 或空格）
读取解密后 NTFS 引导扇区 `0x48` 至 `0x4F` 的 8 个字节，按小端整数格式化为 16 位大写十六进制，得到 `AEA862D725790D0E`
![](../assets/posts/2026-shuzheng-cup-preliminary/c7d9f16905fc-file-20261205160832401.png)
AEA862D725790D0E
## 83. 华为备份清单记录的备份时间是什么？（答案格式：YYYY-MM-DD HH:mm:ss，按北京时间（UTC+8），日期与时间用一个半角空格分隔）
在info.json中找到时间戳：1794899961932
转换得到
![](../assets/posts/2026-shuzheng-cup-preliminary/316c6b35176a-file-20261205160832398.png)
2026-11-17 15:19:21
## 84. 苹果备份中“文件闪传”的安装包名是什么？（答案格式：只填完整包名，保留原始大小写，使用英文句点）
第68题我们知道app信息以base64的格式保存，我们直接搜索对应的base64值5paH5Lu26Zeq5Lyg
![](../assets/posts/2026-shuzheng-cup-preliminary/1a419d9e18f8-file-20261205160832393.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/7723a71cbe51-file-20261205160832397.png)
com.xiaolifaa.FastFileTransfer
# 二、移动终端取证分析（第85–98题）
## 85. 请分析手机检材，查看通话记录，2026-10-06 当天共拨出几次电话？（答案格式：5）
![](../assets/posts/2026-shuzheng-cup-preliminary/9fdf6bb7e469-file-20261205160832391.png)
2
## 86. 请分析手机检材，根据短信内容，机主在10月8日当天向李某转入一笔钱，数目是多大？（答案格式：10000）
![](../assets/posts/2026-shuzheng-cup-preliminary/a44823e3e49e-file-20261205160832390.png)
48000
## 87. 请请分析手机检材，找出机主的备用邮箱。（答案格式：user_name@example.com）
备忘录里面
![](../assets/posts/2026-shuzheng-cup-preliminary/e1787fe2fe03-file-20261205160832389.png)
lee_backup@example.com
## 88. 请分析手机检材，回答九月份差旅报销多少钱？（答案格式：2000）
![](../assets/posts/2026-shuzheng-cup-preliminary/e3eb61ccc428-file-20261205160832388.png)
1206
## 89. 请分析手机检材，回答safari中最后访问的地址？（答案格式：http(s)://xxx.xxxx.xxx/xxxx）
![](../assets/posts/2026-shuzheng-cup-preliminary/d193f6f86c35-file-20261205160832387.png)
https://pan.example.com/share/8f2c9a
## 90. 请分析手机检材，本机用漫阅（manyue）app最后打开过的漫画叫什么？（答案格式：暴走漫画）
先定位到app的历史记录
![](../assets/posts/2026-shuzheng-cup-preliminary/4ff87d2ddd95-file-20261205160832386.png)
查看时间戳最后一个打开的
![](../assets/posts/2026-shuzheng-cup-preliminary/5af94f5e18c0-file-20261205160832385.png)
无声告白
## 91. 接上题，哪款漫画已下载的章节最多？（答案格式：暴走漫画）
同路径下
![](../assets/posts/2026-shuzheng-cup-preliminary/e745450bbf5d-file-20261205160832383.png)
导出来查看一下
![](../assets/posts/2026-shuzheng-cup-preliminary/e992f69a0fb7-file-20261205160832382.png)
星海地图
## 92. 接上题，书架中最早加入收藏的漫画的时间。（答案格式：2026-01-01 08:00:00）
在local_favorite.db中
![](../assets/posts/2026-shuzheng-cup-preliminary/054b7f7488de-file-20261205160832381.png)
2026-07-02 02:43:03
## 93. 请分析手机检材，该用户曾在多个漫画平台登录过。按本案基准时间 2026-10-10 12:00:00（UTC+8），有个平台的登录凭据还没过期、仍然可以使用，该平台上的用户名是什么？（答案格式：platform_username）
在同路径下有一个tracker_bindings.db，里面就有其它的平台的登陆凭证，转换一下就能知道答案
![](../assets/posts/2026-shuzheng-cup-preliminary/eec5c1debcb6-file-20261205160832380.png)
invisible_lee
但是为什么呢？我刚看到这个题的时候以为不止一个软件，要去其它软件找答案。所以没有第一时间做出这道题目。
先看看这是个什么软件
![](../assets/posts/2026-shuzheng-cup-preliminary/8b8c57481bc5-file-20261205160832379.png)
这下知道了，原来这个软件这是个阅读器，用法是从网上导入漫画源，有其它平台的登陆凭证再正常不过了
## 94. 接上题，用户添加的多个内容源里，被停用的那个源，站点域名是什么？（答案格式：nightnav-comic.example）
知道了这是个什么软件之后我们打开comic_source文件夹，里面有几个源的配置文件
挨个看一下发现只有yehang的是false
![](../assets/posts/2026-shuzheng-cup-preliminary/1563d67086d5-file-20261205160832378.png)
nightnav-comic.example
## 95. 请分析手机检材，多邻国账号的用户正在学习的语言代码是什么？（答案格式：fr）
还真有这软件。。。甚至url就是拼音，估计包名也是了
![](../assets/posts/2026-shuzheng-cup-preliminary/7c21f5ceba53-file-20261205160832377.png)
甚至下一题还提示了文件名com.duolingo.DuolingoMobile.plist，不过解析这个plist火眼失败了，得自己解析
![](../assets/posts/2026-shuzheng-cup-preliminary/a96529795948-file-20261205160832376.png)
es
## 96. 该设备上的 Duolingo 配置保存在 com.duolingo.DuolingoMobile.plist 中。该 plist 里有一个 com.duolingo.DuolingoMobile.FeatureFlags 字典。请统计该字典中布尔型（true/false）功能开关的总数。（答案格式：100）
先讲字段提取出来，再去搜有多少个True和False
![](../assets/posts/2026-shuzheng-cup-preliminary/98eed2262a4d-file-20261205160832375.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/d44febd367c6-file-20261205160832374.png)
一共88个
## 97. 接上题，上述 bool 型功能开关中，值为 true 的有多少个？（答案格式：50）
见上题
14
## 98. 接上题，键 ios_mid_lesson_duo_haptics_enabled 的值是什么？（答案格式：true）
![](../assets/posts/2026-shuzheng-cup-preliminary/10c5acd58097-file-20261205160832365.png)
true
整个手机检材比那个综合检材慈眉目善多了。。。
# 五、服务器取证（第109–118题）
## 109. 比对附件《线索视频.mp4》的画面、文字和配音，确定服务器内与其对应的完整导出视频。该视频文件名是什么？提交格式：仅填写视频文件名，包含小写扩展名，不含目录，如 sample.mp4。
挨个放一遍就是了
![](../assets/posts/2026-shuzheng-cup-preliminary/39ac8f1dd675-file-20261205161819156.png)
export_7318.mp4
## 110. 第1题目标成片生成任务的本地工作台登录账号是什么？提交格式：仅填写工作台登录账号，保留原始大小写，如 admin_test
先跳转到文件夹，再来到工作台的文件夹
![](../assets/posts/2026-shuzheng-cup-preliminary/a14403c71806-file-20261205162335889.png)
定位到文件名
![](../assets/posts/2026-shuzheng-cup-preliminary/611148320a5c-file-20261205162124971.png)
material_edit
## 111. 已知案发服务器IPv4地址为172.23.194.128，查明目标成片在本地工作台生成的完整HTTP分享链接，包含协议、地址、端口和完整分享标识。提交格式：填写完整HTTP URL，不加尾部斜杠或查询参数，如 http://192.168.10.20:8080/s/a1b2c3d4e5f6。
查看同路径下的py文件
![](../assets/posts/2026-shuzheng-cup-preliminary/184eb78233d5-file-20261205163623294.png)
可知服务只接受以 `/s/` 开头的 GET/HEAD 请求，其他路径返回 404
![](../assets/posts/2026-shuzheng-cup-preliminary/7e69be6e1f24-file-20261205163754356.png)
端口8392
![](../assets/posts/2026-shuzheng-cup-preliminary/60d56016e8d4-file-20261205164032286.png)
share_id=859e2b811ee7
综上，答案为
http://172.23.194.128:8392/s/859e2b811ee7
## 112. 目标成片首次通过分享链接被下载的最早时间是多少？换算为北京时间，精确到秒。
查看http.log
![](../assets/posts/2026-shuzheng-cup-preliminary/4bff3daf863c-file-20261205164313279.png)
2026-11-14 23:43:52
## 113. 服务器上有一份素材Q-218的授权说明已被删除。恢复该文件，写出其中的授权编号。提交格式：仅填写授权编号，如 LIC-000-0000。
我还以为是文件呢，找了半天没找到，翻图片的时候发现是照片
签名恢复一下
![](../assets/posts/2026-shuzheng-cup-preliminary/04b698e86669-file-20261205164817227.png)
LIC-218-4705
## 114. 已知工作流草稿目录最新一次提交的内容曾被改写。请找出改写前那次提交的工单号。提交格式：仅填写工单号，如 AB-0001。
先从上题的图片跳转到对应文件夹，搜索log
![](../assets/posts/2026-shuzheng-cup-preliminary/e953e6f9a512-file-20261205165229813.png)
里面的信息有点绕，大家看看ai的解释
![](../assets/posts/2026-shuzheng-cup-preliminary/61afc12227a0-file-20261205165752892.png)
WH-0314
## 115. /etc/fstab中，挂载到/opt/vsynth的卷以UUID标识。该UUID对应的LVM逻辑卷名称是什么？提交格式：仅填写逻辑卷名，如data-lv
lovelycarve可以直接看到
![](../assets/posts/2026-shuzheng-cup-preliminary/9191b04a18cf-file-20261205171347066.png)
vsynth-data
## 116. 服务器上nginx站点，其server_name配置的域名是什么？提交格式：仅填写域名，如 www.example.com。
固定路径了，做多了就有肌肉记忆了
![](../assets/posts/2026-shuzheng-cup-preliminary/5336c5f15509-file-20261205165938377.png)
wh-promo.example.com
## 117. MySQL数据库wms的出库单表outbound_order中，发货日期为2026-11-14的一批出库单，仓库编码被事后统一改成了SELF。还原改动前的数据，提交被修改的出库单数量。提交格式：仅填写整数，如 10。
先导出该文件
![](../assets/posts/2026-shuzheng-cup-preliminary/bd3e22de8cdf-file-20261205171656075.png)
火眼的数据库工具可以解析它：
![](../assets/posts/2026-shuzheng-cup-preliminary/9aee0b4e7a1e-file-20261205175728280.png)
找到mysql的日志文件，编写脚本解析
![](../assets/posts/2026-shuzheng-cup-preliminary/9b1ff6a15576-file-20261206202418464.png)
![](../assets/posts/2026-shuzheng-cup-preliminary/6ff311381211-file-20261206202404399.png)
总共38个
## 118. 2026-11-14日，通过SSH密码方式登录成功多少次？提交格式：仅填写整数，如 3。
![](../assets/posts/2026-shuzheng-cup-preliminary/35c519e6d542-file-20261205170303342.png)
7
