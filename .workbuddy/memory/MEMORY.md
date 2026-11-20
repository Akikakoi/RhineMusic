# RhineMusic（原 RhineLabUI）项目长期备注

- 项目形态：2026-09-20 用户发原档案终端截图，明确恢复为档案终端（三维阵列选档），播放器转向（RhineMusic 曲目库主界面）放弃；转向代码留在 Git 历史 4933661..062f21d 可找回。工作区已从基线 a0fb9ea 恢复全部档案终端源码与资产。
- 2026-09-21 更新：用户选择再次推进 RhineMusic，但明确"不要恢复之前的播放器代码，不满意之前做的"——旧转向的平面双栏列表形态被否定。新方向：在现有档案终端上魔改，保留三维阵列/波浪/抽取/解密灵魂，卡片换音乐实体，抽取=选曲播放，不删 three.js。旧代码仅作交互逻辑参考，不作恢复基线。
- 2026-09-21 已定：五列阵列保留，用占位曲目撑满 40 格；开场动画先保持不变；卡片实体选定黑胶唱片袋（磁带盒/CD 盒 demo 已否）。
- 2026-09-21 资产：黑胶套模型由 art/build_vinyl_sleeve.mjs（three.js GLTFExporter，非 Blender）导出 public/assets/vinyl-sleeve.glb 与 vinyl-sleeve-assembly.glb。**本机未装 Blender、无 Blender MCP**，这一偏离 AGENTS.md 建模要求，补齐 Blender 后需按 verification/VINYL-CARD-ASSET.md 的契约重建。表面名与拆解组见该文档。
- 2026-09-21 阵列已接入黑胶套（第 1、2 步完成）：scene.ts 默认资产换成 vinyl-sleeve.glb，阵列实例白名单加 Sleeve_Paper，抽取时唱片沿 +X 滑出 2.75 取代玻璃解密揭示；theme-material 补暗色色。核对入口 reference/vinyl-array-review.html。**坐标约定：档案卡 GLB 的 Y 是 0→3.7（原点在下边缘）、Z 前移 0.058，新资产必须同约定，否则卡片浮空。** 查看器仍用 archive-assembly.glb。
- 2026-09-21 曲库与播放（第 3、4 步完成）：content/tracks.json 五列 × 8 = 40 条（6 条真实音源 + 34 条 pending 占位，用户要求占位撑满五列）；src/data.ts 改读曲库但保留旧函数名；详情右栏 NOW PLAYING，播放走 audio.configure/setPaused/skip/seek（与设置迷你播放器同一链路）。验证与遗留见 verification/MUSIC-LIBRARY-AND-PLAYBACK.md。旧转向遗留的 src/player.css 含 .transport 规则，新面板类名统一用 playback- 前缀避让；该文件与 archive-playground 等建议后续清理。
- 2026-09-21 晚间后续会话（21:19–22:46，未在我这份日志里展开，记录见 .workbuddy/memory/2026-09-21.md 尾部与 verification/）：播放中可调进度（#playback-seek range + --seek-progress 填充 + musicSeeking 共用 + seek 放开暂停限制，回归断言在 check-playback 2b）；滑套正面印刷由 scene.ts drawLabel 承担；阵列卡片曲名标签（src/track-atlas.ts 图集 4×10 + UV 注入 + 斜立索引卡，坑：InstancedMesh+onBeforeCompile 叠 themeMaterial/cacheKey/instanceColor 会整网格静默消失）。
- 2026-09-21 深夜：用户不要阵列曲名标签 → 两处场景创建点调 setTrackLabels(false)（机制保留在 scene.ts/track-atlas.ts，待新方案再开）；顺带修编号双横线 bug（id 从 X-001 改 RM-002 后 slice(2) 取到负号，改按 - 分段取尾）。回归与 build 通过。表面名与拆解组见该文档；尚未接入 src/scene.ts。
- 无头验证：本机通用脚本 .tools/screenshot.ps1（Edge 无头 + --virtual-time-budget + --enable-unsafe-swiftshader + user-data-dir 隔离）；dev server 要作为后台任务直接跑 npx vite --port 5190 --strictPort，`npm run dev &` 会随包装 shell 退出而死。
- 交互回归：npm run check:playback（scripts/check-playback.mjs，puppeteer-core 驱动系统 Edge，不下载浏览器），复核模式暴露只读 window.rhineMusicState()。删临时产物时注意：.tools/card-entity 下的 edge-profile* 是 Edge 的 user-data-dir，每个 27–37 MB，沙箱的回收站机制删不掉（trash-failed / Some operations were aborted），需要用户手动 Remove-Item；截图与 DOM 转储可正常删除。

- 提交与推送：仅在被用户明确要求时执行 git commit / push（2026-09-20 用户指示，覆盖 AGENTS.md 中"完成验证后直接提交"的旧授权）。文档与验证照常做，只是不落提交。
- Git 身份：本机无全局 identity。2026-09-20 历史重建后提交改用 -c user.name="Akikakoi" -c user.email="Akikakoi@users.noreply.github.com"（用户 GitHub 账号，贡献需计入此身份）。旧的 LBEILC 身份仅属原作者，不得再用于提交。
- 远端：music = git@github.com:Akikakoi/RhineMusic.git（主仓库）；origin = LBEILC/RhineLabUI（原作者仓库，只作上游参考，不推送）。
- 历史重建（2026-09-20，用户授权方案 A）：RhineMusic 仓库历史已用 orphan 分支压成单提交 4a58791（作者 Akikakoi），并强推覆盖远端 main；原完整历史（含原作者提交与 RhineMusic 转向代码 4933661..062f21d）仅存本地分支 backup-pre-rewrite，未推送。README 顶部已加 LBEILC/RhineLabUI 出处声明；LICENSE 及字体许可文件原样保留。
- 推送大文件坑：github.com SSH 22 端口传 >18MiB 会被 Connection reset by peer（国内网络）；解法 GIT_SSH_COMMAND="ssh -F C:/Users/Yuki/.workbuddy/ssh-github-443.conf"（走 ssh.github.com:443，配置含 accept-new）。
- 环境坑：git rm 在本机 shim 下可能连带删除整个目录（用 Remove-Item -LiteralPath 绝对路径替代，safe-delete 钩子拦截的文件忽略即可）；PowerShell 调 git 的退出码 1 多为 stderr 噪音；vite dev 文件监听偶发失效，改完代码验证前重启 dev server；无头验证用系统 Edge --headless --screenshot（需 --user-data-dir 隔离 + powershell -File 包装）。
- 用户 mp3 与 public/audio/manifest.json 的曲目条目保持未提交（个人音乐是否入库待用户决定）。
