# Huasheng Brasil

使用 Node.js 22.12+，运行 npm ci 和 npm run dev。npm run build 输出静态目录 dist，部署到站点根目录或子目录。仅部署 dist。

双击独立版「产品导入.html」，或在 npm ci 后双击 importer.html，选择未压缩的原始 PPTX。工具按幻灯片 XML 编号列出内嵌位图，首段文字仅作名称建议，需核对并填写巴西葡语。不会还原裁剪、组合图形或母版。把导出的 public.zip 解压到 public，备份并替换 products.json。替换后重新构建。公开仓库请仅提交可公开素材。

视频放 public/videos。将 public/products.json 对应产品的 video 设为 videos/文件名.mp4（推荐 H.264），也支持 HTTPS 地址。空值显示即将上线。steps 可选，第一组为葡语步骤，第二组为中文。示例边几、标志及动画仅用于演示。
