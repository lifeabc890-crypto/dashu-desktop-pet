大鼠桌面宠物 v1.0 —— Windows 和 Mac 都能用

【下载哪个？】
· Windows 10/11（64位）→ dashu.exe（约 76 MB），双击即用，不用装 Python
· Mac 苹果芯片（M1/M2/M3/M4）→ dashu-mac-arm64.dmg（约 84 MB）
· Mac Intel 芯片 → dashu-mac-x86_64.dmg（约 87 MB）
  不确定 Mac 芯片类型：点左上角苹果图标 →「关于本机」，写「Apple M...」选 arm64，写「Intel...」选 x86_64。
· 想改台词/时间/城市 → dashu-source.zip（源码包，不需要可不下载）

【Mac 怎么装】
双击 .dmg，把里面的 DaShu 拖进「应用程序」，之后从启动台打开即可，不用装 Python。
第一次打开若提示「无法打开，因为来自身份不明的开发者」：按住 Control 点图标 →「打开」，或到「系统设置 → 隐私与安全性」点「仍要打开」。这是没买苹果签名证书，不是病毒。

【Windows 怎么用】
下载 dashu.exe，建议改名为「大鼠.exe」放桌面，双击运行。告别守护只认桌面上的「大鼠.exe」，不改名也能用，只是没有挽留窗。

附件用英文名是因为 GitHub Release 不支持中文文件名（会被改成 default.exe 之类），功能完全一样，校验值不变。

SHA-256 校验值（同一版本不变）：
dashu.exe              4c5a0b005d821a7e11b778c5d96b273d88b45f3c017a4ab63cdd98e13c5e5713
dashu-mac-arm64.dmg    06c5ee4feee45dfb37852eae6fcc282973ebbbe2acae5eca1ba16c1b9f23c13f
dashu-mac-x86_64.dmg   1fe6ee46f3cf517652ce72fc6ca2717e387b8e40d5994fd41ee26ee3e977b359
dashu-source.zip       0dd16d7a791543194e2797d90f9ada4b647e40829550307cff8dce9ee386c015

核对方法：Windows 在 cmd 里执行 certutil -hashfile 文件名 SHA256；Mac 在终端执行 shasum -a 256 文件名。每个安装包旁边也附了同名 .sha256 文件可直接对照。
