# 3D 房屋空间 · 大型卡通豪华套房

一个 23×16 米大平层、八区的大型豪华套房 3D 空间，卡通动漫风，可在浏览器里点进去逛。当前版本 v12。

## 直接看

打开 `index.html` 就能看，不需要装任何东西，不需要服务器。`index.html` 是 v12 的完整导出，1.3MB，单文件，所有资源都已内联。

也可以开 GitHub Pages：仓库 Settings → Pages → Source 选 main 分支，就能得到一个公开访问地址。

## 在自己的 Muse 里复刻

看 `REPLICATION.md`：里面有完整复刻提示词，包括技术栈、布局、全部设计规则、参数和参考项目出处。把 `index.html` 和 `REPLICATION.md` 一起交给你的 Muse，让它按提示词重建。

复刻出来的空间和这个版本一模一样：同一套布局、同一套家具、同一套描边、草和树的做法。

## 设计要点

- 全屋加强卡通描边和边界，相邻物体用颜色和明暗拉开对比，边缘不再糊成一团。
- 分级墨线：外轮廓粗约 1.5px、内部接缝细约 0.85px、远景再细，线宽随相机距离缩放；暖棕墨色 #3a2f2a 代替纯黑描边。
- 每种材质给明暗两档（顶面亮、侧面暗一档），同材质相邻件之间加种子微差。
- 程序化表面纹理，shader 里画，不用贴图文件：木地板 plank 缝线、地砖勾缝、布艺织纹、墙面细点。
- 草按 SimonDev Quick_Grass 的做法：顶点 shader 里扩展成整根草叶，实例化渲染，约一万五千根，根到尖渐变、叶尖逆光透亮、风摆按高度加权。
- 树按吉卜力卡通着色 + TreeLab 的做法：光分 2–3 档柔和台阶，逆光叶发黄绿透光，树冠分层叶块、有缺口透光。
- 性能护栏：实例化加 LOD 加视锥/距离裁剪；pixelRatio 封顶 2，平时最高画质、卡了才降；像素比 1.5 是底线。

## 参考项目

- littlecity.io — Derek Yao 的开源手绘微缩城市建造，MIT，https://github.com/yaoderek/littlecity.io
- SimonDev Quick_Grass — 对马岛 GDC 2021 草系统复刻，MIT，https://github.com/simondevyoutube/Quick_Grass
- ghibli-threejs — 吉卜力卡通着色，https://github.com/nicksonthc/ghibli-threejs
- Kenney Nature Kit — CC0，https://kenney.nl/assets/nature-kit
- Quaternius Stylized Nature MegaKit — CC0
- kittu.pro、vinish.dev — 卡通建筑抛光思路，只学造型

详细规则和参数见 `REPLICATION.md`。空间本身不含任何用户个人数据。

## 版本

- v12：草叶改成立体多段弯曲几何，根尖渐变可见，簇内更密（2026-12-09）
- v11：草和树按开源做法重做，房子小幅抛光
- v10：草坪、树、花瓶三处重做
- v9：按 littlecity.io 借鉴点优化，分级墨线与分组描边
