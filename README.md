# SAIG 2026 · #13 豚豚互助单担保结算

选手 37 · 仅使用虚拟积分，演练账本按访客隔离。

[交互演示](https://fuyoupeng-p13.onrender.com/) · [演示录像](https://github.com/fuyoupeng2007/SAIG-2026-P13-Tuntun-Escrow/releases/download/p13-v1/P13.mp4)

按页面引导，先用 S01 发单，再用 S02 接单和交付。确认收货后检查 12 积分放款。第二单等待 10 秒查看自动退回。第三单尝试发起争议并分配 10.01 积分，核对双方到账和冻结池余额。

## 本地启动
在仓库根目录执行 `docker build -t tuntun13 .` 和 `docker run --rm -p 8080:8080 tuntun13`，打开 http://localhost:8080/ 。前端入口为 frontend/Demo13.tsx，接口实现见 backend/main.py，站点入口为 site13.py。重启后演练数据可能重置。
